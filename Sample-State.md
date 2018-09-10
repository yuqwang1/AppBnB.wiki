Sample State

entities:{


     spots: {
      1: {
        id: 1,
        title: "Your NY Home",
        details: "The house is owned by ...",
        booking_id: 1,
        review_id: 1,
        host_id: 5,
        location: "42nd Street Grand Center Ave...",
        cost: "$100 per day",
        img_url: "http://www.hotel31.com/wpcontent/uploads/2016/08/home-b.jpg",
        bedroom: 2,
        beds: 2,
        bath: 3,
      },
      2: {
        id: 2,
        title: "Second to Best Place in NY",
        details: "Located in Long Island City...",
        booking_id: 2,
        review_id: 2,
        host_id: 7,
        location: "38 th Street 5th Ave...",
        img_url: "http://www.hotel31.com/wpcontent/uploads/2016/08/home-b.jpg",
        cost: "$100 per day",
        bedroom: 3,
        beds: 3,
        bath: 5,
      },
    },

    bookings: {
      5: {
        id: 5,
        spot_id: 2,
        user_id: 1,
        check_in: '2018-07-30T03:24:00',
        check_out: '2018-08-05T03:25:00',
      },
      7: {
        id: 7,
        spot_id: 12,
        user_id: 3,
        check_in: '2018-09-15T03:24:00',
        check_out: '2018-09-16T03:25:00',
      },
    },

    Reviews: {
      1: {
        id: 1,
        spot_id: 2,
        user_id: 1,
        comments: 'A great service!',
        ratings: 5,
      },
      2: {
        id: 2,
        spot_id: 2,
        user_id: 3,
        comments: 'Not as good as expected...',
        ratings: 3,
      },
    },

    users: {
      1: {
        id: 1,
        name: 'John'
        email: 'John@yahoo.com'
        img_url: 'https://dummy.link.com/pictures/hello'
        booling_id: 2
      },
      5: {
        id: 5,
        name: 'Jack'
        email: 'Jack@gmail.com'
        img_url: 'https://dummy.link.com/pictures/world'
        booking_id: 3
      },
    },

    errors: {
      login: ["Incorrect email/password combination"],
      booking: ["Invalid Dates"]
      reviews: ["Review comments cannot be blank"]
    },
 
    errors: {
      login: ["Incorrect email/password combination"],
      booking: ["Invalid Dates"]
      reviews: ["Review comments cannot be blank"]
    },
 
    session: { currentUserId: 2 }
 
}