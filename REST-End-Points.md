## Chef
**GET /api/v1/chefs** - Returns all the chefs(populated with example data):

    [
        {
            id: 1,
            name: "Chef Tabrez",
            email: "cheftabrez@gmail.com",
            rating: 4.2,
            address: "Pearl Nacre Apartments, Boopasandra, Bangalore - Karnataka"
        },
        {
            id: 2,
            name: "Chef Sher",
            email: "chefsher@gmail.com",
            rating: 4.6,
            address: "Near Indiranagar Metro station, Bangalore - Karnataka"
        }
    ]

**GET /api/v1/chefs/chef_id/{chef_id}** - Returns the chefs bearing the {chef_id} along with his menus(populated with example data):

    {
        id: 1,
        name: "Chef Tabrez",
        email: "cheftabrez@gmail.com",
        rating: 4.2,
        address: "Pearl Nacre Apartments, Boopasandra, Bangalore - Karnataka"
        menus: [{
            id: 1,
            chef_id: 2,
            name: "Mughlai Cuisine - Chef Tabrez",
            max_capacity: 16,
            min_capacity: 4,
            menu_items: [{
                id: 1,
                menu_id: 1,
                menu_items_category_id: 1,
                name: "Shikampur Kebabs"
            },
            {
                id: 1,
                menu_id: 1,
                menu_items_category_id: 2,
                name: "Mutton Dum Fusion Biryani"
            },
            {
                id: 1,
                menu_id: 1,
                menu_items_category_id: 3,
                name: "Shahi Sheer Kurma"
            }]
        },
        {
        
        }]
    }