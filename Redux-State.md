```store = {
  session: {},
  allSpots: {
    [spotId]: {
      spotData,
    },
    optionalOrderedList: [],
  },
  spotReviews: {
    [reviewId]: {
      reviewData,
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
};```