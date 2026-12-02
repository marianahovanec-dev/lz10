<img width="1352" height="130" alt="image" src="https://github.com/user-attachments/assets/9cc3f664-e7de-468f-8245-64178aa79ac8" />

# Завдання А
## Алгоритм програми
Створити однозв'язний список дійсних чисел (std::forward_list<double>) і вивести його початкові елементи у перший ListBox (очистивши його перед виводом).

Ініціалізувати два ітератори: prev — на before_begin(), а curr — на begin().

Виконувати цикл, доки curr != list.end():

визначити ітератор на наступний елемент (nextIt = std::next(curr));

перевірити, чи існує наступний елемент (nextIt != list.end()) і чи належить його значення діапазону [10; 20] (*nextIt >= 10.0 && *nextIt <= 20.0);

якщо умова виконується, видалити поточний елемент curr (який стоїть перед числом із проміжку [10; 20]) за допомогою curr = list.erase_after(prev);

якщо умова не виконується, зсунути обидва ітератори вперед (prev = curr; ++curr;).

Очистити другий ListBox і вивести до нього елементи зміненого списку.
## Код
```
	private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
		std::forward_list<double> list = { 5.4, 14.2, -3.8, 10.0, 27.6, 20.0, 9.1 };

		listBox1->Items->Clear();
		for (double x : list) {
			listBox1->Items->Add(x.ToString());
		}

		auto prev = list.before_begin();
		auto curr = list.begin();

		while (curr != list.end()) {
			auto nextIt = std::next(curr); // Переглядаємо наступний елемент
			if (nextIt != list.end() && *nextIt >= 10.0 && *nextIt <= 20.0) {
				// Видаляємо curr (він стоїть перед елементом у діапазоні [10; 20])
				curr = list.erase_after(prev);
			}
			else {
				prev = curr;
				++curr;
			}
		}

		listBox2->Items->Clear();
		for (double x : list) {
			listBox2->Items->Add(x.ToString());
		}
	}
```
<img width="1099" height="649" alt="image" src="https://github.com/user-attachments/assets/d4e75b40-69de-4ce9-bc97-023c9410f55f" />

# Завдання Б
## Алгоритм програми
Створити однозв'язний список прізвищ (std::forward_list<std::string>) і вивести початковий список у ListBox вихідних даних.

Зчитати текст нового прізвища з TextBox, прибрати зайві пробіли та перевірити, чи рядок не порожній (у разі порожнього поля вивести повідомлення і завершити обробку).

Перетворити введений рядок у тип std::string і пересунути ітератор від begin() на 2 позиції вперед, щоб вказати на третій елемент списку.

Якщо третій елемент знайдено (it != group.end()), вставити нове прізвище одразу після нього методом group.insert_after(it, newSurname); якщо у списку менше трьох елементів — додати в кінець списку та попередити користувача.

Очистити ListBox результату і вивести до нього оновлений список прізвищ.
## Код
```
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
	std::forward_list<std::string> group = { "Коваленко", "Шевченко", "Бондаренко", "Ткаченко", "Кравченко" };

	// 1. Початковий список прізвищ
	listBox3->Items->Clear();
	for (const std::string& s : group) {
		listBox3->Items->Add(gcnew System::String(s.c_str()));
	}

	// 2. Зчитуємо нове прізвище з TextBox
	System::String^ newSurnameClr = textBox1->Text->Trim();
	if (System::String::IsNullOrWhiteSpace(newSurnameClr)) {
		MessageBox::Show("Введіть прізвище!");
		return;
	}

	msclr::interop::marshal_context context;
	std::string newSurname = context.marshal_as<std::string>(newSurnameClr);

	// 3. Знаходимо третій елемент і вставляємо після нього
	auto it = group.begin();
	int steps = 0;
	while (it != group.end() && steps < 2) {
		++it;
		steps++;
	}

	if (it != group.end()) {
		group.insert_after(it, newSurname);
	}
	else {
		MessageBox::Show("У списку менше 3 елементів, додано в кінець.");
		auto last = group.before_begin();
		for (auto cur = group.begin(); cur != group.end(); ++cur) {
			last = cur;
		}
		group.insert_after(last, newSurname);
	}

	// 4. Виводимо оновлений список
	listBox4->Items->Clear();
	for (const std::string& s : group) {
		listBox4->Items->Add(gcnew System::String(s.c_str()));
	}
}
```
<img width="1015" height="607" alt="image" src="https://github.com/user-attachments/assets/95f85963-ec19-435f-aa65-ba5651b4d7af" />

# Висновок.
Під час виконання роботи було реалізовано графічний інтерфейс у Windows Forms з використанням TabControl для зручного розміщення двох завдань. Опрацьовано роботу з однозв'язним списком std::forward_list та ітераторами у C++/CLI: виконано видалення елементів перед числами з діапазону [10; 20] (варіант 15) та додавання нового прізвища з TextBox після третього елемента списку.
