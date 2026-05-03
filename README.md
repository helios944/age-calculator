# 🎂 Age Calculator Web App

A simple and responsive **Age Calculator** built using **HTML, CSS, and JavaScript**. This app allows users to input their date of birth and instantly calculate their current age in years.

---

## 📌 Features

* 📅 User-friendly date picker for selecting Date of Birth
* ⚡ Instant age calculation on button click
* 🧠 Smart logic to handle whether the birthday has occurred this year
* 🎨 Clean and modern UI with smooth hover effects
* 📱 Responsive design for different screen sizes

---

## 🛠️ Tech Stack

* **HTML5** – Structure of the application
* **CSS3** – Styling and layout
* **JavaScript (Vanilla JS)** – Logic and interactivity

---

## 📂 Project Structure

```
age-calculator/
│
├── index.html      # Main HTML file
├── style.css       # Styling file
├── app.js          # JavaScript logic
└── search.png      # Favicon/icon
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/helios944/age-calculator.git
```

### 2. Navigate to the Project Folder

```bash
cd age-calculator
```

### 3. Open in Browser

Simply open the `index.html` file in your browser:

```bash
open index.html
```

Or double-click the file.

---

## 💡 How It Works

1. User selects their **Date of Birth** using the date input field.
2. When the **"Calculate Age"** button is clicked:

   * The app checks if the input is empty.
   * If valid, it calculates age using the current date.
3. The result is displayed dynamically:

   ```
   You are XX Years Old.
   ```

### 🧮 Age Calculation Logic

* Age is calculated by subtracting birth year from current year.
* It checks whether the birthday has already occurred this year:

  * If not, it subtracts **1** from the calculated age.

---

## 🖼️ UI Preview

* Centered card layout
* Soft shadows and rounded corners
* Interactive button with hover animation
* Clean typography using **Nunito Sans**

---

## ⚠️ Edge Cases Handled

* Empty input validation
* Correct handling of birthdays that haven't occurred yet this year
* Singular vs plural ("Year" vs "Years")

---

## 🔧 Possible Improvements

* Show age in **years, months, and days**
* Add **real-time calculation** without button click
* Include **dark mode**
* Improve accessibility (ARIA labels, keyboard navigation)
* Add animations for result display

---

## 🙌 Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📧 Contact

If you have any questions or suggestions, feel free to reach out!

---

⭐ If you like this project, consider giving it a star on GitHub!
