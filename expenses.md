expense = []

def add_expense():
    category = input("Введите категорию расходов: ")
    amount = float(input("Введите сумму: "))
    expense.append([category, amount])

def show_expense():
    if not expense:
        print("Нет расходов для отоброжения")
        return
    
    print("\nВсе расходы:")
    ctn = 1
    for expens in expense:

        print(f"{ctn}. Категория: {expens[0]}, Сумма: {expens[1]}")
        ctn += 1

def total_expense():
    total = sum(i[1] for i in expense)
    print(f"Общая сумма: {total}")

def main_menu():
    while True:
        print("\nМеню:")
        print("1. Добавить расход")
        print("2. Просмотреть расходы")
        print("3. Общая сумма")
        print("4. Выход")

        a = input("Выберете действие: ")

        if a == "1":
            add_expense()
        elif a == "2":
            show_expense()
        elif a == "3":
            total_expense()
        elif a == "4":
            print("Досвидания!")
            break
        else:
            print("Неверный ввод попробуйте ещё раз.")

if __name__ == "__main__":
    print("Добро пожаловать в приложение учета!")
    main_menu()
