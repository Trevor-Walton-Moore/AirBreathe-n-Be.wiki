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