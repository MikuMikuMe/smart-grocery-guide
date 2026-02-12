# smart-grocery-guide

Here's a complete Python program for the "smart-grocery-guide" project. This program intends to assist users in optimizing their grocery trips by generating efficient shopping lists based on user preferences, dietary restrictions, and current pantry inventory information. The program includes comments for clarity and basic error handling.

```python
from typing import List, Dict
import json
import os

class SmartGroceryGuide:
    def __init__(self, inventory_file: str, user_preferences_file: str):
        self.inventory_file = inventory_file
        self.user_preferences_file = user_preferences_file
        self.inventory = self.load_file(inventory_file)
        self.user_preferences = self.load_file(user_preferences_file)
    
    def load_file(self, file_path: str) -> Dict:
        """Load JSON data from a file."""
        if not os.path.exists(file_path):
            print(f"File {file_path} not found. Returning empty data.")
            return {}
        try:
            with open(file_path, 'r') as file:
                return json.load(file)
        except json.JSONDecodeError as e:
            print(f"Error reading {file_path}: {e}")
            return {}
    
    def save_file(self, data: Dict, file_path: str):
        """Save JSON data to a file."""
        try:
            with open(file_path, 'w') as file:
                json.dump(data, file, indent=4)
        except IOError as e:
            print(f"Error saving to {file_path}: {e}")

    def generate_shopping_list(self) -> List[str]:
        """Generate an optimized shopping list."""
        shopping_list = []
        try:
            preferred_foods = self.user_preferences.get('preferred_foods', [])
            dietary_restrictions = set(self.user_preferences.get('dietary_restrictions', []))
            current_inventory = self.inventory.get('items', {})
            
            for food, details in preferred_foods:
                food_name = food.get('name')
                is_restricted = dietary_restrictions.intersection(details.get('ingredients', []))
                if not food_name:
                    continue
                if is_restricted:
                    print(f"Skipping {food_name} due to dietary restrictions.")
                    continue
                required_quantity = details.get('required_quantity', 0)
                current_quantity = current_inventory.get(food_name, 0)
                if current_quantity < required_quantity:
                    shopping_list.append(f"{food_name} (need {required_quantity - current_quantity})")
        except Exception as e:
            print(f"Error generating shopping list: {e}")

        return shopping_list

    def update_inventory(self, purchased_items: Dict[str, int]):
        """Update inventory based on purchased items."""
        try:
            for item, quantity in purchased_items.items():
                if item in self.inventory['items']:
                    self.inventory['items'][item] += quantity
                else:
                    self.inventory['items'][item] = quantity
            self.save_file(self.inventory, self.inventory_file)
        except Exception as e:
            print(f"Error updating inventory: {e}")

    def display_inventory(self):
        """Display the current pantry inventory."""
        try:
            print("Current Pantry Inventory:")
            for item, quantity in self.inventory.get('items', {}).items():
                print(f"{item}: {quantity}")
        except Exception as e:
            print(f"Error displaying inventory: {e}")

def main():
    guide = SmartGroceryGuide('inventory.json', 'user_preferences.json')
    while True:
        print("\nSmart Grocery Guide")
        print("1. Generate Shopping List")
        print("2. Update Inventory")
        print("3. Display Inventory")
        print("0. Exit")

        choice = input("Enter your choice: ")
        if choice == '1':
            shopping_list = guide.generate_shopping_list()
            print("\nShopping List:")
            for item in shopping_list:
                print(item)
        elif choice == '2':
            purchased_items_str = input("Enter purchased items in 'name:quantity' format, separated by commas: ")
            purchased_items = {i.split(':')[0].strip(): int(i.split(':')[1].strip())
                               for i in purchased_items_str.split(',')}
            guide.update_inventory(purchased_items)
        elif choice == '3':
            guide.display_inventory()
        elif choice == '0':
            break
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main()
```

### Key Features of the Program:
- **File Handling**: The program reads and writes JSON files (`inventory.json` and `user_preferences.json`) to manage inventory and user preferences.
- **Shopping List Generation**: The program generates optimized shopping lists based on the user's current pantry inventory and preferences, taking dietary restrictions into account.
- **Error Handling**: The program includes basic error handling to manage file I/O errors and JSON decode errors.
- **User Interaction**: A simple command-line interface is provided to interact with the program, allowing users to generate a shopping list, update inventory, or view the current pantry inventory.

### Example JSON Files:
Here is a simple example of what the `inventory.json` and `user_preferences.json` could look like.

#### inventory.json:
```json
{
    "items": {
        "apples": 5,
        "bananas": 2
    }
}
```

#### user_preferences.json:
```json
{
    "preferred_foods": [
        {"name": "apples", "required_quantity": 10, "ingredients": []},
        {"name": "milk", "required_quantity": 1, "ingredients": ["dairy"]}
    ],
    "dietary_restrictions": ["dairy"]
}
```

This program should assist users in optimizing their grocery trips by providing efficient shopping lists while considering their pantry inventory and dietary restrictions.