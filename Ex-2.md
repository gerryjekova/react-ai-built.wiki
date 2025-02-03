![image](https://github.com/user-attachments/assets/36a1f579-0768-4dec-a2c3-520334ea9c28)

## Prompt:
```
generate me a form in javascript that accepts user input as a string and prints out the input backwards
```
## Reply:
Gotcha! Here's a simple JavaScript form that takes a user's input, reverses the string, and displays the result.

🔹 How It Works:
- The user types a string into the input field.
- When they click the "Reverse" button, JavaScript captures the input.
- The string is reversed using .split('').reverse().join('').
- The reversed string is displayed on the page.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reverse String Form</title>
</head>
<body>
    <h2>Reverse Your Input</h2>
    <form id="reverseForm">
        <input type="text" id="userInput" placeholder="Type something..." required>
        <button type="submit">Reverse</button>
    </form>
    <p>Reversed Output: <span id="output"></span></p>

    <script>
        document.getElementById("reverseForm").addEventListener("submit", function(event) {
            event.preventDefault(); // Prevents page reload
            
            let inputText = document.getElementById("userInput").value;
            let reversedText = inputText.split('').reverse().join('');

            document.getElementById("output").textContent = reversedText;
        });
    </script>
</body>
</html>
```
## 🔹 Breakdown:
### **HTML:** A simple form with an input field and a button.
### **JavaScript:**
 - Listens for the form submission (submit event).
 - Uses event.preventDefault() to stop the page from reloading.
 - Reads the input, reverses it using .split('').reverse().join('').
 - Displays the reversed string inside the <span> tag.
🔥 Try it out in your browser! Let me know if you want any modifications. 🚀
