# Store Examples for projects

The examples below are to provide suggestions and inspiration for designing
your own redux store shapes.

**There is not only one correct way to implement your Redux store shape.**

Please feel free to deviate if it makes sense to you for your project.

**Only implement slices of state as you need it.** Most of these examples are
designed with 3+ features. Pick the parts you as you implement that feature.

## AirBnb Store Shape:

There are two examples for AirBnB, there are pros and cons to each approach.

For the "beginner" example, you have less nested state which may help avoid
certain kinds of bugs. However you will need to write more code for each of
different slices of states since they each need their own reducer.

For the "intermediate" example, the data structure is more nested. This should
mean less files, reducers and code. This is closer to the implementation you
would expect for typical projects.

### _BEGINNER_ AirBnb Store Shape:

```js
store = {
  // To keep things simple and not have nested objects/arrays we are going to
  // separate the route logic. (Refer to API Docs for more information)
  session: {},
  allSpots: {
    [spotId]: {
      spotData,
    },
    optionalOrderedList: [],
  },
  // Notice how singleSpot has more information than the allSpots slice.
  // Refer to your API Docs to find out what your response is for each route and match accordingly.
  singleSpot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData,
    },
  },
  // This slice of state can be used for a single spot component of some sort.
  spotReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },
  // While this slice of state can be used for a component showing all of the user's own reviews.
  // Note the difference between the two data structures and make changes according to your API Docs.
  userReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      Spot: {
        spotData,
      },
      ReviewImages: [imagesData],
    },
  },
  

```
-->