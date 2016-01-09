-- User
rails generate model user name image address

-- Chef
rails generate model chef name email rating:float address

-- Menu
rails generate model menu chef_id:integer name 

-- MenuItems
rails generate model menu_item menu_id:integer name menu_items_category_id:integer

-- MenuItemscategory
rails generate model menu_items_category name

-- Booking
rails generate model booking menu_id user_id

-- Price
rails generate model price menu_id json_for_chef_and_customer_price??

