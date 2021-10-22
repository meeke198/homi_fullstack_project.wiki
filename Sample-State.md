{
    entities: {

        users: {
            1: {
                id: 1,
                name: "Leo Nguyen",
                email: "leonguyen198@gmail.com"
                birthday: 08/19/1991

            },
            2: {
                id: 2,
                name: "Chloe Tran",
                email: "chloetran198@gmail.com"
                birthday: 02/19/1992
            },
            3: {
                id: 3,
                name: "Mia Pham",
                email: "miapham2201@gmail.com"
                birthday: 01/22/1991
            }
        },

        products: {
            1: {
                id: 1,
                product_name: "Lifted top coffee table",
                description: "Safe space funiture for living room",
                category_id: 1,
                labor_estimate: 10 hours,
                image_url: "./assets/imgages/lifted_top_table.jpg"
                price: 150
                sellerId: 1
            },
        },
        
         cart: {
            1: {
                id: 1,
                user_id: 2
            }
          },
        cartItems: {
            1: {
                id: 1,
                cart_id: 1,
                product_id: 1,
                quantity: 1,
            },
            2: {
                id: 2,
                userId: 5,
                product_id: 3,
                quantity: 1
            }
        },

        reviews: {
            1: {
                id: 30,
                reviewer_id: 2,
                product_id: 1,
                content: "Worth the money, suitable for small room!",
                rating: 5
            }
         },

        ui: {
            loading: true/false
        },

        errors: {
            login: ["Incorrect username or password. Please try again."]
        },

        session: {
            currentUserId: 3
        }
}