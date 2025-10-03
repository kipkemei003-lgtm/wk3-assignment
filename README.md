 calculate_discount(price, discount_percent):
    """
    Calculate the final price after applying a discount.
    
    Parameters:
    price (float): The original price of the item
    discount_percent (float): The discount percentage
    
    Returns:
    float: The final price after discount if discount is 20% or higher, 
           otherwise the original price
    """
    if discount_percent >= 20:
        discount_amount = price * (discount_percent / 100)
        final_price = price - discount_amount
        return final_price
    else:
        return price

# Main program
def main():
    # Prompt user for input
    try:
        original_price = float(input("Enter the original price of the item: $"))
        discount_percentage = float(input("Enter the discount percentage: "))
        
        # Calculate final price
        final_price = calculate_discount(original_price, discount_percentage)
        
        # Display results
        print(f"\nOriginal Price: ${original_price:.2f}")
        print(f"Discount Percentage: {discount_percentage}%")
        
        if discount_percentage >= 20:
            discount_amount = original_price * (discount_percentage / 100)
            print(f"Discount Amount: ${discount_amount:.2f}")
            print(f"Final Price after {discount_percentage}% discount: ${final_price:.2f}")
        else:
            print("No discount applied (discount must be 20% or higher)")
            print(f"Final Price: ${final_price:.2f}")
            
    except ValueError:
        print("Error: Please enter valid numbers for price and discount percentage.")

# Run the program
if __name__ == "__main__":
    main()# wk3-assignment
