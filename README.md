class Smartphone:
    def __init__(self, brand, model, storage):
        self.brand = brand
        self.model = model
        self.storage = storage  # in GB
        self._battery_level = 100  # Encapsulated (protected)

    def make_call(self, number):
        return f"Calling {number} from {self.brand} {self.model}..."

    def get_battery_status(self):
        return f"Battery at {self._battery_level}%"

    def use_battery(self, amount):
        self._battery_level = max(0, self._battery_level - amount)
        return f"Used {amount}%, remaining: {self._battery_level}%"
        class GamingSmartphone(Smartphone):
    def __init__(self, brand, model, storage, cooling_system):
        super().__init__(brand, model, storage)
        self.cooling_system = cooling_system

    # Polymorphism: overriding use_battery
    def use_battery(self, amount):
        reduced_amount = amount * 0.8  # Cooling system saves 20% battery
        self._battery_level = max(0, self._battery_level - reduced_amount)
        return f"Gaming mode: Used {reduced_amount:.1f}%, remaining: {self._battery_level:.1f}%"
        phone1 = Smartphone("Apple", "iPhone 14", 128)
phone2 = GamingSmartphone("Asus", "ROG Phone 6", 256, "Liquid Cooling")

print(phone1.make_call("123-456-7890"))
print(phone1.use_battery(15))
print(phone1.get_battery_status())

print(phone2.make_call("987-654-3210"))
print(phone2.use_battery(20))  # Polymorphic behavior
print(phone2.get_battery_status())
Calling 123-456-7890 from Apple iPhone 14...
Used 15%, remaining: 85%
Battery at 85%
Calling 987-654-3210 from Asus ROG Phone 6...
Gaming mode: Used 16.0%, remaining: 84.0%
Battery at 84.0%
