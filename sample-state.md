{
  entities: {
    trails: {
      1: {
        id: 1,
        name: "Wildcat Peak Trail",
        overview:"Wildcat Peak Trail via Laurel Canyon and Sylvan Trail is a 3.2 mile heavily trafficked loop trail located near Berkeley, California that features beautiful wild flowers and is rated as moderate. The trail is primarily used for hiking, running, and nature trips and is accessible year-round.",
        description:"This scenic loop takes you from the Tilden Park Environmental Education Center to the summit of Wildcat Peak via the Jewel Lake, Sylvan, Peak and Laurel Canyon trails. Terrific views of the Bay Area and a variety of plants and birds keep this route interesting throughout. This route may be very muddy in wet weather.",
        difficulty: "Moderate",
        length: 3.2,
        elevation: 672,
        routeType: "Loop",
        lat: 37.90486,
        lng: -122.24505,
        parkId: 21
      },
      2: {
        id: 2,
        name: "Inspiration Point Trail",
        overview:"Inspiration Point to Wildcat Peak is a 4 mile heavily trafficked out and back trail located near Kensington, California that offers the chance to see wildlife and is rated as moderate. The trail is primarily used for hiking, walking, running, and bird watching and is best used from March until October.",
        description:"4.6 mi round trip on paved trail. Beautiful views of whole Bay Area. Good for biking or hiking. Went off pavement at Peace Park sign, about 1/4 mile to stone circle with fabulous views of Bay and Mt Diablo. Room to sit and enjoy early lunch or snack. This was out and back. One can continue on the Nimitz for a longer walk for many miles. Lot can fill up but there is additional parking along the road for a few cars. Suitable any time of the year.",
        difficulty: "Moderate",
        length: 4.0,
        elevation: 452,
        routeType: "Out & back",
        lat: 37.90486,
        lng: -122.24505,
        parkId: 21
      },
      3: {
        id: 3,
        name: "Glacier Point to Half Dome",
        overview:"Glacier Point to Half Dome is a 20.3 mile heavily trafficked out and back trail located near Yosemite Valley, California that features a waterfall and is only recommended for very experienced adventurers. The trail is primarily used for hiking and is best used from June until September.",
        description:"Enjoy gorgeous views of Half Dome from Glacier Point before you begin your hike. Soak in the views as you descend from Glacier Point toward Illilouette Falls. Wear sunscreen, as this section of trail is quite exposed. A couple of miles of elevation loss take you over the top of the falls, a great place to filter water or cool off. Continuing onward, the next few miles contain some elevation gains and losses, with plenty of tree cover for shade and breaks. Enjoy continual peeks at Half Dome and the valley floor along this stretch of trail. Approximately 6 miles in, you will approach Nevada Falls, a popular destination which many hike to via 4 mile trail. There is plenty of space at the top of the falls for a lunch or snack break, as well as photo ops before you continue your journey to Half Dome. Pit toilets are also located just past the falls as you continue toward Half Dome. The trail is easy to moderate at this point, as you approach Little Yosemite Valley Backpackers Camp and branch off toward Half Dome. Signs are well marked and easy to follow in this area. Another couple of miles bring you to the approach of Half Dome, where you will begin your +2 mile ascent with permit in hand.",
        difficulty: "Hard",
        length: 3.2,
        elevation: 672,
        routeType: "Out & back",
        lat: 37.72736,
        lng: -119.57502,
        parkID: 37
      }
    },
    parks: {
      21: {
        id: 21,
        name: "Tilden Regional Park",
        acreage: 2079,
        hours: "Monday 5:00 am - 10:00 pm | Tuesday 5:00 am - 10:00 pm | Wednesday 5:00 am - 10:00 pm | Thursday 5:00 am - 10:00 pm |Friday 5:00 am - 10:00 pm | Saturday 5:00 am - 10:00 pm | Sunday 5:00 am - 10:00 pm",
        description: "Tilden Regional Park, also known as Tilden Park, is a 2,079-acre regional park in the East Bay, part of the San Francisco Bay Area in California. It is between the Berkeley Hills and San Pablo Ridge.",
        webLink: 'http://www.ebparks.org/parks/tilden.htm',
        lat: 37.90486,
        lng: -122.24505,
        state: "California"
      },
      37: {
        id: 37,
        name: "Yosemite National Park",
        acreage: 759620,
        hours: 'Monday: All day | Tuesday: All day | Wednesday: All day | Thursday: All day | Friday: All day | Saturday All day | Sunday All day',
        description: "With over 3.5 million yearly visitors from throughout the world, the iconic Yosemite National Park is known for some of the most beautiful hikes and landscapes in the United States. There are over 800 miles of trails to explore through Yosemite Valley, Tuolumne Meadows, and Wawona. Yosemite has so much to see including the sequoias, the flower filed meadows and valleys left behind from the glaciers, the highest waterfall in the United States, and the spectacular Half Dome and El Capitan.",
        contact: 2093720200,
        fbLink: 'https://www.facebook.com/YosemiteNPS',
        twitterLink: 'https://twitter.com/YosemiteNPS',
        webLink: 'https://www.nps.gov/yose/index.htm',
        lat: 37.72736,
        lng: -119.57502,
        state: "California"
      }
    },
    reviews: {
      345: {
        id: 345,
        body: "Lovely green grass after the rains, 360 degree views.",
        rating: 5,
        activityDate: 2021-11-06,
        authorId: 17989,
        trailId: 1
      },
       9876: {
        id: 9876,
        body: "bit rocky and strangely muddy but great view",
        rating: 4,
        activityDate: 2021-08-22,
        authorId: 569,
        trailId: 2
      }
    },
    tags: {
      1: {
        id: 1,
        body: "Muddy"
      },
      2: {
        id: 2,
        body: "Hiking"
      }, 
      3: {
        id: 3,
        body: "Running"
      },
      4: {
        id: 4,
        body: "Wildlife"
      }  
    },
    trailTags: {
      1: {
        id: 1,
        tagId: 3,
        trailId: 1
      },
      2: {
        id: 2,
        tagId: 4,
        trailId: 1
      }
    },
    parkTags: {
      1: {
        id: 1,
        tagId: 3,
        parkId: 21
      },
      2: {
        id: 2,
        tagId: 4,
        parkId: 37
      }
    }
  },
  ui: {
    loading: true/false,
    mapModal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 387 }
}