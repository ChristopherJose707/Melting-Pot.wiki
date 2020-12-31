```js
{
    entities: {
        users:{
            1: {
                id: 1,
                handle: "san",
                bio: "I am a voracious eater",
                photoId: 14124,
                photoUrl: "profile.com",
                friends: [3,5,10,11,32],
                likedRecipes: [1,6,32,52],
                recipesPosted: [5,7,10,32],
                dietaryRestrictions: ["vegan", "meat only", "etc"]
            }
        },
        recipes: {
            1: {
                _id: ObjectId("sldjfsldkjfldskfjsd"),
                authorId: ObjectId("jajfnorwidn,mdna"),
                name: "Ramen",
                story: "good!",
                ingredients: ["a", "b", "c"],
                instructions: ["1...", "2...", "3..."],
                comments: [ObjectId("jflaksjdfalks;djf"), ObjectId("klfdlkjfasl;dkf")],
                cookingTime: "1hr",
                difficulty: "easy",
                category: "meat",
                numLikes: 10,
                photoUrl: "url.com"
            }
        },
        events: {
            4: {
                id: 4,
                hostId: ObjectId(ar;esdjfnmcc,x),
                location: "location",
                description: "sdjfowiejfos",
                date: "12/31/2020",
                startTime: "12:00 am PST",
                endTime: "3:00am PST",
                photoUrl: "url2.com"
            }
        },
        photos: {
          1: {
                _id: 1,
                fileLink: 'fileURL'
          }
        },
        comments: {
            1: {
                id: 1,
                authorId: ObjectId(xmn,cvrjasmdfd),
                recipeId: ObjectId(oxicjvowiaojas),
                body: "sldjfoeiwjfoiwjef"
            }
        },
        likes: {
            1: {
                id: 1,
                likerId: ObjectId(mnc,nfdmcnva),
                recipeId: ObjectId(uoqifndksjafja)
            }
        }
    },
    session: { isAuthenticated: true/false, currentUser: user },
    errors: {
        session: ["Incorrect username/password combination"]
    }
}
```