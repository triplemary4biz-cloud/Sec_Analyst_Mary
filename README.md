
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(amount, "deposited successfully.")
        else:
            print("Invalid deposit amount.")

    def withdraw(self, amount):
        if amount <= 0:
            print("Invalid withdrawal amount.")
        elif amount > self.__balance:
            print("Insufficient balance.")
        else:
            self.__balance -= amount
            print(amount, "withdrawn successfully.")

    def get_balance(self):
        return self.__balance


# User enters the initial balance
balance = float(input("Enter initial balance: "))
account = BankAccount(balance)

# User enters deposit amount
deposit_amount = float(input("Enter amount to deposit: "))
account.deposit(deposit_amount)

# User enters withdrawal amount
withdraw_amount = float(input("Enter amount to withdraw: "))
account.withdraw(withdraw_amount)

# Display final balance
print("Current Balance:", account.get_balance())