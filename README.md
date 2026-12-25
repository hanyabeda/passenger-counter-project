# passenger-counter-project
A simple Passenger Counter app built using HTML, CSS, and JavaScript. It allows users to count passengers and save previous counts.

Passenger Counter

📌 About The Project

Passenger Counter is a simple web application built to count passengers. Users can increase the counter and save the current number of passengers.

This project was created to practice the basics of JavaScript and understand how to interact with HTML elements.

🛠️ Technologies Used

* HTML5: Used to create the structure of the webpage.
* CSS3: Used to style and design the application.
* JavaScript: Used to handle the counter logic and user interactions.

⚙️ JavaScript Code Explanation

1. Getting HTML Elements

let saveEl = document.getElementById("save-el")
let countEl = document.getElementById("count-el")

* let: Used to declare variables.
* document: Represents the HTML document.
* getElementById(): Selects an HTML element using its ID.
* saveEl: Stores the element where saved counts will appear.
* countEl: Stores the element that displays the current count.

2. Initializing the Counter

let count = 0

* Creates a variable named count.
* Sets the initial counter value to zero.

3. Increment Function

function increment() {
    count += 1
    countEl.textContent = count
}

* function: Used to create a reusable block of code.
* increment(): The function responsible for increasing the counter.
* count += 1: Increases the count by one.
* textContent: Updates the text displayed inside the HTML element.

4. Save Function

function save() {
    let countStr = count + " - "
    saveEl.textContent += countStr
    count = 0
    countEl.textContent = count
}

* save(): Saves the current passenger count.
* countStr: Stores the current count as a string.
* +: Combines the count with a separator.
* +=: Adds the new saved count to the existing text.
* count = 0: Resets the counter to zero.
* countEl.textContent = count: Updates the displayed counter after saving.

🎯 What I Learned

Through this project, I practiced:

* JavaScript Variables.
* Functions.
* Increment Operators.
* String Concatenation.
* DOM Manipulation.
* getElementById().
* textContent.
* Updating HTML elements using JavaScript.

## 📸 Preview

![Passenger Counter Preview](preview.png.png)

👨‍💻 Author

Hany Mohamed Ebeda
