```store = {
  session: {},
  posts: {
     allPosts: {},
     currentPost:{},
     singlePost: {},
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