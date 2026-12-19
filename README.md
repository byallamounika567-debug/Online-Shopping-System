# Online-Shopping-System
# Online Shopping System

products = {
    1: {"name": "Laptop", "price": 45000},
    2: {"name": "Mobile", "price": 15000},
    3: {"name": "Headphones", "price": 1500},
    4: {"name": "Keyboard", "price": 800},
    5: {"name": "Mouse", "price": 500},
    6: {"name": "Smart Watch", "price": 2500}
}

cart = {}


# Display products
def display_products():
    print("\n----- AVAILABLE PRODUCTS -----")

    print("ID\tProduct\t\tPrice")

    for product_id, details in products.items():
        print(
            f"{product_id}\t"
            f"{details['name']}\t\t"
            f"Rs.{details['price']}"
        )


# Search product
def search_product():
    name = input("Enter product name: ").lower()

    found = False

    for product_id, details in products.items():
        if name in details["name"].lower():
            print(
                f"ID: {product_id}, "
                f"Name: {details['name']}, "
                f"Price: Rs.{details['price']}"
            )
            found = True

    if not found:
        print("Product not found!")


# Add product to cart
def add_to_cart():
    display_products()

    try:
        product_id = int(input("\nEnter Product ID: "))
        quantity = int(input("Enter Quantity: "))

        if product_id not in products:
            print("Invalid Product ID!")

        elif quantity <= 0:
            print("Quantity must be greater than zero!")

        else:
            cart[product_id] = (
                cart.get(product_id, 0) + quantity
            )

            print("Product added to cart successfully!")

    except ValueError:
        print("Please enter valid numbers!")


# View cart
def view_cart():
    if not cart:
        print("\nYour cart is empty!")
        return

    print("\n----- SHOPPING CART -----")

    total = 0

    for product_id, quantity in cart.items():

        product = products[product_id]

        amount = product["price"] * quantity

        total += amount

        print(
            product["name"],
            "| Quantity:", quantity,
            "| Price: Rs.", amount
        )

    print("-------------------------")
    print("Total Amount: Rs.", total)


# Remove product
def remove_from_cart():
    if not cart:
        print("Your cart is empty!")
        return

    try:
        product_id = int(
            input("Enter Product ID to remove: ")
        )

        if product_id in cart:
            del cart[product_id]
            print("Product removed successfully!")

        else:
            print("Product not found in cart!")

    except ValueError:
        print("Enter a valid Product ID!")


# Place order
def place_order():
    if not cart:
        print("Your cart is empty!")
        return

    view_cart()

    confirm = input(
        "\nDo you want to place the order? (yes/no): "
    ).lower()

    if confirm == "yes":
        print("\nOrder placed successfully!")
        print("Thank you for shopping with us!")

        cart.clear()

    else:
        print("Order cancelled!")


# Main menu
while True:

    print("\n===== ONLINE SHOPPING SYSTEM =====")

    print("1. Display Products")
    print("2. Search Product")
    print("3. Add to Cart")
    print("4. View Cart")
    print("5. Remove from Cart")
    print("6. Place Order")
    print("7. Exit")

    choice = input("\nEnter your choice: ")

    if choice == "1":
        display_products()

    elif choice == "2":
        search_product()

    elif choice == "3":
        add_to_cart()

    elif choice == "4":
        view_cart()

    elif choice == "5":
        remove_from_cart()

    elif choice == "6":
        place_order()

    elif choice == "7":
        print("Thank you! Visit again.")
        break

    else:
        print("Invalid choice! Please try again.")
