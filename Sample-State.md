```js
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Bruce",
                lastName: "Wayne",
                email: "batman@imnotreal.com"
            },
            2: {
                id: 2,
                firstName: "Peter",
                lastName: "Parker",
                email: "spiderman@imnotreal.com"
            }
        },
        businesses: {
            1: {
                id: 1,
                name: "App Academy",
                city: "New York",
                state: "NY",
                zip_Code: "10011",
                streetAddress: "90 5th Ave",
                hours: {"M": "9am to 5pm", "T": "9am to 5pm"},
                phone: "(415) 935-3408",
                website: "www.appacademy.io",
                ownerId: 1,
                reviewsIds: [2],
                imagesIds: [2],
                category: ["Pizza", "coffee"]
            },
            2: {
                id: 2,
                name: "Blah",
                city: "New York",
                state: "NY",
                zipCode: "12345",
                streetAddress: "13 elm street",
                hours: {"M": "9am to 5pm", "T": "9am to 5pm"},
                phone: "87393-4448",
                website: "blah.blah.com",
                ownerId: 2,
                reviewsIds: [1],
                imagesIds: [1],
                category: ["Computer repairs"]
            }
        },
        reviews: {
            1: {
                id: 1,
                body: "Meh",
                rating: 1,
                authorId: 2,
                businessId: 1,
                reviewerImgIds: [1]
            },
            2: {
                id: 2,
                body: "Pizza here is gud",
                rating: 5,
                authorId: 1,
                businessId: 2,
                reviewerImgIds: [2]
            }
        },
        images: {
            1: {
                id: 1,
                imgUrl: "image_url_here",
                businessId: 1
            },
            2: {
                id: 2,
                imgUrl: "image_url_here",
                businessId: 2
            }
        },
        reviewer_img: {
            1: {
                id: 1,
                imgUrl: "image_url_here",
                authorId: 1
            },

            2: {
                id: 2,
                imgUrl: "image_url_here",
                authorId: 2
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reviewBody: ["Body cannot be blank"],
        reviewRating: ["Rate this business to submit your review"]
    },
    session: {
        currentUserId: 1
    }
}

```