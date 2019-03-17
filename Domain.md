# Domain Doc 1.0

Aggregate module for various internal domain functions.

# Adapters Doc 1.0

## Summary

Contains adapters for all our scrollable views, for dynamic population of data models. These classes
also contain view holders for their associated UI elements, but will probably separate this out in the
future for more clarity.

Here are some standard adapters and how they are implemented.

## `FoodAdapter.java`

Used in `MenuFragment` as the adapter of `FoodItem`s for each Cafe or Dining Hall's (`FoodPlace`)
menu items. Number of `FoodAdapter`s is equal to the number of menus a `FoodPlace`.

Switches on if Cafe or Dining Hall, based on constructor arguments. Then sets proper UI elements:

* Dining Hall food items have food types
* Cafe food items have prices

Also includes favorite button, which resorts list of food items on click.

```java

imageView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (listOfFavorites != null && listOfFavorites.contains(foodItem.getName())) {
                    listOfFavorites.remove(foodItem.getName());
                    SerializableUtilities.saveObject(context, listOfFavorites);
                    imageView.setImageResource(R.drawable.pre_favorite);

                } else if (listOfFavorites != null) {
                    listOfFavorites.add(foodItem.getName());
                    SerializableUtilities.saveObject(context, listOfFavorites);
                    imageView.setImageResource(R.drawable.post_favorite);

                    mFirebaseAnalytics = FirebaseAnalytics.getInstance(FoodAdapter.this.context);
                    Bundle bundle = new Bundle();
                    bundle.putString("food_item", foodItem.getName());
                    mFirebaseAnalytics.logEvent("favorited_food_item", bundle);
                }

                if (foodType == FoodPlaceAdapter.FoodType.Cafe) {
                    Collections.sort(foodItems, CustomComparators.FacilityComparators.getFoodSortByFavorite(OpenCafeActivity.selfReference));
                } else if (foodType == FoodPlaceAdapter.FoodType.DiningHall) {
                    Collections.sort(foodItems, CustomComparators.FacilityComparators.getFoodSortByFavorite(OpenDiningHallActivity.selfReference));
                }

                MenuFragment.refreshLists();
            }
        });
```

## `FoodPlaceAdapter.java`

Defines `FoodType` enum that serves as switch for later UI stuff. Defines view holder for `FoodPlace`s
for Dining Halls and Cafes cards to display on the `FoodFragment` screen. Clicking on cards launches the respective
`Open\*Activity.java` for Dining Hall of Cafe.

```java
 public ViewHolder(View itemView) {
            super(itemView);
            nameTextView = (TextView) itemView.findViewById(R.id.name);
            imageView = (ImageView) itemView.findViewById(R.id.image);
            openStatusTextView = (TextView) itemView.findViewById(R.id.open_status);

            itemView.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    Intent intent;

                    // set the current cafe/dining hall and start the right intent
                    if (foodType == FoodType.Cafe) {
                        Cafe cafe = (Cafe) mFoodPlaceList.get(getAdapterPosition());
                        OpenCafeActivity.setCafe(cafe);
                        intent = new Intent(mContext, OpenCafeActivity.class);
                        mContext.startActivity(intent);
                    } else if (foodType == FoodType.DiningHall) {
                        DiningHall diningHall = (DiningHall) mFoodPlaceList.get(getAdapterPosition());
                        OpenDiningHallActivity.setDiningHall(diningHall);
                        intent = new Intent(mContext, OpenDiningHallActivity.class);
                        mContext.startActivity(intent);
                    }

                }
            });
        }
```

Similar to `GymAdapter.java` in the card view design. Possibly modularize this in the future.

Above references view and sets onClickListener for the entire card. On click, switches on food tpe
and creates the appropriate intent for launching `Open\*Activity.java`

## `LibraryAdapter.java`

Important feature is the filter, that returns a list of `Library`s given a search string. Searches all
`Library` objects fetched, depending on name of library. Possibly to search for other fields as well,
including location or description, but might be confusing to users.

Also features favorite button, as with some other list adapters, and auto sorts based on favorites and AZ.
This style of adapter is pretty standard, and a variant is used for `ResourceAdapter.java` as well. Possible
to standardize this and make it more modular.

## `MainMenuAdapter.java`

Defines adapter for `Category`s in the main menu (navigation drawer really). The name is misleading imo, and
probably need a better main menu splash screen instead of having the user see an open nav drawer as the first
screen on launch.

# Fragments Doc 1.0

## Summary

Some fragments. Most common use is fragment open on navigation drawer selection.

## `FoodFragment.java`

Inflates layout with two horizontally scrolling RecyclerViews for displaying DiningHall
and Cafe cards.

```
        // set up dining hall RecyclerView
        mDiningRecyclerView = (RecyclerView) layout.findViewById(R.id.dining_hall_recycler_view);
        mDiningRecyclerView.setHasFixedSize(true);
        mDiningRecyclerView.setLayoutManager(new LinearLayoutManager(getActivity(), LinearLayoutManager.HORIZONTAL, false));
        mDiningHallList = new ArrayList<>();
        mDiningRecyclerView.setAdapter(new FoodPlaceAdapter(getContext(), mDiningHallList, FoodPlaceAdapter.FoodType.DiningHall));

        // set up cafe RecyclerView
        mCafeRecyclerView = (RecyclerView) layout.findViewById(R.id.cafe_recycler_view);
        mCafeRecyclerView.setHasFixedSize(true);
        mCafeRecyclerView.setLayoutManager(new LinearLayoutManager(getActivity(), LinearLayoutManager.HORIZONTAL, false));
        mCafeList = new ArrayList<>();
        mCafeRecyclerView.setAdapter(new FoodPlaceAdapter(getContext(), mCafeList, FoodPlaceAdapter.FoodType.Cafe));
```

Clicking on RecylerView components will launch `OpenCafeActivity` or `OpenDiningHallActivity` accordingly.
For details, see the corresponding adapters.

Fetches information from the backend asynchronously by using `enqueue`, making UI prompts
accordingly with refresh button and toasts.

```

    private void getDining() {

        mDiningHallsCall.enqueue(new retrofit2.Callback<DiningHallsResponse>() {
             @Override
             public void onResponse(Call<DiningHallsResponse> call, Response<DiningHallsResponse> response) {

                mDiningHallList = (List<FoodPlace>) response.body().getDiningHalls();

                mDiningHallLabel.setVisibility(View.VISIBLE);
                mDiningRecyclerView.setVisibility(View.VISIBLE);
                mProgressBar.setVisibility(View.GONE);
                mDiningRecyclerView.setAdapter(new FoodPlaceAdapter(getContext(), mDiningHallList, FoodPlaceAdapter.FoodType.DiningHall));

             }

             @Override
             public void onFailure(Call<DiningHallsResponse> call, Throwable t) {
                mProgressBar.setVisibility(View.GONE);
                mRefreshWrapper.setVisibility(View.VISIBLE);
                Toast.makeText(getContext(), "Unable to retrieve dining hall data, please try again",
                        Toast.LENGTH_SHORT).show();
             }
         });
    }
```

# Main Activities Doc 1.0

## Summary

Contains some main screens and activities that the user sees throughout the application lifecycle.

## `Open\*Activity.java`

These activities represent the different screens (from the Navigation Drawer) that the user can choose
to display on screen. The `Open\*Activity` sets up the layouts and views, and is dynamically populated by
a fragment `\*Fragment`, which is similarly named. e.g. `OpenDiningHallActivity` and `OpenCafeActivity` are
jointly controlled by the `FoodFragment`. `OpenLibraryActivity` is controlled by the `LibraryFragment`.

Before usage of `Open\*Activity`, we must first set the object which it will display using a `set\*` method.
Upon activity start and view inflation from XML, we check if data has loaded using the method `exitIfNoData`.

```
// from LibraryFragment.java
  mLibraryList.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                OpenLibraryActivity.setLibrary(mAdapter.getItem(i));
                Intent intent = new Intent(getContext(), OpenLibraryActivity.class);
                startActivity(intent);
            }
        });
...

// from OpenLibraryActivity.java
    public static void setLibrary(Library l) {
        library = l;
        Log.d(TAG, library.toString());
    }

    private void exitIfNoData() {
        if (library == null) {
            finish();
        }
    }
```

## `SplashActivity.java`

The splash screen the user sees upon app start. This activity starts and critical services in the background
such as initiating the `BMRetrofitController` instance for all network calls to the back end service.

## `MainActivity.java`

This is horribly named. This activity is started after 'SplashActivity' sleeps. Its main purpose is to
set up the `utilities/NavigationGenerator` that populates the navigation drawer on the left side of the
screen.

# Models Doc 1.0

## Summary

Contains Java object models for important data classes. Those that are pulled and populated from the
back end must use proper Retrofit annotation syntax, specifying serialized names:

```
    @SerializedName("breakfast_menu")
    private ArrayList<FoodItem> breakfastMenu;

    @SerializedName("breakfast_open")
    private Date breakfastOpen;

    @SerializedName("breakfast_close")
    private Date breakfastClose;
```

## `FoodPlace.java`

Not too creative (Rustie), so both `DiningHall`s and `Cafe`s extend `FoodPlace`. The syntax for using
the related `adapters/FoodPlaceAdapter` uses enums:

```
    public enum FoodType {
        DiningHall,
        Cafe
    }
    ...
    public FoodPlaceAdapter(Context context, List<FoodPlace> foodPlaces, FoodType type) {
        mFoodPlaceList = foodPlaces;
        mContext = context;
        foodType = type;
    }
```

## `/responses`

Contain POJO responses from the backend, used in conjunction with Retrofit.

 

# Services Doc 1.0

## `BMAPI.java`

The Berkeley Mobile (back end) API. Defines all the endpoints we can call using Retrofit-defined
annotation syntax. Responses are received in POJO format after automated parsing. They should be populated
first into `models/responses` objects, and then into `models` objects, since our back end provides everything
in a JSON array.

e.g. a response from `/dining_halls` is received as an array `{"dining_halls": \[...\]}`, and as such, it
is first populated into a `models/responses/DiningHallResponse` object that contains an array of
`DiningHall` objects:

```
public class DiningHallsResponse {

    @SerializedName("dining_halls")
    private ArrayList<DiningHall> diningHalls;

    public ArrayList<? extends FoodPlace> getDiningHalls() {
        return diningHalls;
    }

}
```

The `DiningHall` objects should also be read as POJO:

```

public class DiningHall extends FoodPlace{


    @SerializedName("breakfast_menu")
    private ArrayList<FoodItem> breakfastMenu;

    @SerializedName("lunch_menu")
    private ArrayList<FoodItem> lunchMenu;

    @SerializedName("dinner_menu")
    private ArrayList<FoodItem> dinnerMenu;

    @SerializedName("limited_lunch_menu")
    private ArrayList<FoodItem> limitedLunchMenu;

    @SerializedName("limited_dinner_menu")
    private ArrayList<FoodItem> limitedDinnerMenu;

    @SerializedName("breakfast_open")
    private Date breakfastOpen;

    ...
```