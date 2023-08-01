```store = {
  session: {},
  posts: {
     allPosts: {
    },
     singlePost: {
      Owner: {
        ownerData,
      },
    },
  },

  comments: {
   
    post: {
     postData
    },
    user: {
     userData
    },
  },
  likes: {
    user: {
      [postId]: {
        postData,
        Spot: {
          postData,
        },
      },
    },
    post: {
      [postId]: {
        postData,
      },
    },
  },
  follows: {},
};```