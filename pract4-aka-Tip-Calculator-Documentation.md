---

# Choosing Which Project

![image](https://github.com/user-attachments/assets/a23f9064-6b8d-4a4d-8df6-88e9dded1212)


- Empty Activity
    - When we intend to use `jetpack compose`, we choose `empty Activity` .
- Empty View Activity
    - When we intend to use `Java` or `Kotlin`, mainly the `XML` , we choose `Empty views Activity` .
    
    ---
    

If —, you choose Empty Activity, we just have to create the layout itself inside the project.

# Make Layout for XML

- currently, my layout folder does not exist for my `activity_main.xml` :

![image](https://github.com/user-attachments/assets/76cc14bf-8b05-4d0b-a912-8592d61d09e8)


- Then we should make it. in this hierarchy, `app > res` .  inside `res` , we create a new folder, rename it as `layout`, then inside this folder is where the `activity_main.xml` will be created:

![image](https://github.com/user-attachments/assets/21f35099-3b0d-46f7-bce2-b723de1b6803)

# Referencing the XML to the `MainActivity.Kt`

- we created the file, xml. this is where we align our UI. but the app we are building will not be rendered the way we want if it is not referenced.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```

# Creating the Top App bar

- called as toolbar, or action bar.

![image](https://github.com/user-attachments/assets/cee1df64-fb51-44da-a233-fda48c90e6f5)

- In my `Component Tree`, I currently have this hierarchy; A coordinator Layout with a child of main.

![image](https://github.com/user-attachments/assets/ec941191-5f45-46c4-9a21-fc694da5afdd)

- **`CoordinatorLayout`**: Often used for layouts that require coordinated scrolling behaviors, typically with an `AppBarLayout` or `BottomNavigationView`.
- **`ConstraintLayout` (main)**: Inside this, you can position elements relative to each other.

1 ) I converted `Coordinator Layout` to `Constraint Layout`

2 ) Deleted all the widgets and added a `ToolBar`:

```kotlin
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"

    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.appcompat.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="?attr/actionBarSize"
        android:background="?attr/colorPrimary"
        android:elevation="4dp"
        android:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar"
        app:popupTheme="@style/ThemeOverlay.AppCompat.Light"
        app:title="Tip Time"
        />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### Output:

![image](https://github.com/user-attachments/assets/e7bd2d8c-c44c-477a-9d4c-70166e3c2d42)

---

# Input Text and Subtitle

![image](https://github.com/user-attachments/assets/8a08817a-56d8-43b7-92dc-44395d4de9e5))

1 ) now, we create a UI for accepting user inputs. 

![image](https://github.com/user-attachments/assets/f6a1f9d9-a859-40f2-99e2-cb983163e0b6)

2 ) `how’s the service?` . But — before that, we have to make the width size properly.

![image](https://github.com/user-attachments/assets/f1509f2c-b254-4acd-968c-4d9322c21d1f)


```kotlin
   android:layout_width="match_parent"
```

However, the reference has a little space between the edge, a `margin` while ours does not have one.

![image](https://github.com/user-attachments/assets/e0019750-88ec-4f86-8730-041d9526baf3)

setting up the margin right and left:

```kotlin
     android:layout_marginLeft="10sp"
     android:layout_marginRight="10sp"
```

### The Caption

- `"How was the service?` . this is below the user input itself. Let’s drag `TextView` from our `Palette` to our build.

![image](https://github.com/user-attachments/assets/0e2b470a-8a0a-4373-a90e-cc52ef23ef28)

### Text View vs Plain Text

- **TextView** is for displaying static text.
- **EditText** (PlainText) is for user input.

So, if you want to show text to users that they **cannot edit**, use `TextView`. If you want users to be able to **input or edit text**, use `EditText`.

### Output:

![image](https://github.com/user-attachments/assets/14209e17-6885-4fb9-84f4-79868ba4f18c)

---

# Radio Buttons, Subtitle, and Switch

![image](https://github.com/user-attachments/assets/8341521a-f61c-4ab9-896e-faf2846aa974)

---

- Just like before, we drag `Radio Buttons` from the `Palette` into our build, then align and anchor them:

![image](https://github.com/user-attachments/assets/5e30a5a1-42b3-432d-9ea0-2215036a6f04)

- we then add the additional subtitle below the radio buttons, which states `“Round up tip?”` with a `switch` UI besides its right.

![image](https://github.com/user-attachments/assets/5edd173d-5ae7-4874-8209-f44073bdaca5)

- Also, remove the `android:text` attribute from the newly added `Switch`. It should only contain the other attributes, without the text content:

```kotlin
 <Switch
        android:id="@+id/switch1"
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:layout_marginTop="4dp"
        android:minWidth="48dp"
        android:minHeight="48dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.936"
        app:layout_constraintStart_toEndOf="@+id/textView4"
        app:layout_constraintTop_toBottomOf="@+id/radioButton3"
        tools:ignore="UseSwitchCompatOrMaterialXml" />
```

### Output:

![image](https://github.com/user-attachments/assets/877d7844-886b-49dd-b341-38da2d34bf5a)

---

# Calculate Button and Subtitle

![image](https://github.com/user-attachments/assets/e1d840cf-f2f2-4adc-8cb0-ac7de33efb13)

---

- let’s drag `Button` and `TextView` from our `Pallete` to our build:

1 ) the button first:

![image](https://github.com/user-attachments/assets/4e695072-86a8-4b7b-8be6-1cedf5dd77b1)

- let’s set the `layout_width` to `"match_parent"` , this will anchor the `Button's` left side to the `ConstraintLayout's` left side and vice versa.
    - `ConstraintLayout` is the parent.

```kotlin
  <Button
        android:id="@+id/button"
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:layout_marginTop="8dp"
        android:text="@string/calculate"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/switch1" />
```

2 ) then we add the subtitle below with `TextView:`

![image](https://github.com/user-attachments/assets/7a77eab3-5ac0-4b13-b62e-3cdceb406f79)

---

# Programming

- but first, how do you round up a tip? how do you calculate the amount?

### Formula:

```kotlin
Tip = Total Bill * Percentage / 100
```

---

### Flow

1 ) we enter the our `Tip` here:

![image](https://github.com/user-attachments/assets/25a904e4-670e-4717-9d19-4e4806ddf65f)

- for example `101` :
    
![image](https://github.com/user-attachments/assets/77a37f2b-8014-493a-84bf-079960c433f3)
    

2 ) `101`, will be multiplied to which percentage in here and then divided by 100:

![image](https://github.com/user-attachments/assets/1d05a04d-60ac-4af3-a38f-2bf88921a17e)

- for example we choose `Amazing (20%)` ,

![image](https://github.com/user-attachments/assets/801f2392-9159-4a46-b3ee-711f3afb258a)

```kotlin
Tip = 101 * 20 / 100
```

Tip will be calculated and will result to: `20.2` 

### Round up Tip `Switch Button`:

 If, the `round up tip?` switch button is enabled:

![image](https://github.com/user-attachments/assets/087ddce0-eef5-4110-a82e-8373d46fc0c5)

- then of course the tip will be `20` .

## User Inputs

- first, we find the IDs of each:
    - `EditText`
    - `RadioButtons`
    - `SwitchButton`
    - `Button`
    
    <aside>
    📢
    
    As we build the code, some parts of the code snippets will differ from each other.
    
    </aside>
    

## **`EditText`**

To get the user's input from an `EditText` : find the `EditText` ID, and get the Input text as a `String`.

![image](https://github.com/user-attachments/assets/8acabe68-d89f-41b2-9f54-693beac62bd6)

Then in the `Main_Activity.Kt` , we create a variable and assign the ID.

```kotlin
// Find the EditText by its ID
val editText = findViewById<EditText>(R.id.editTextText2)
```

we re-iterate the process for the other three…

## `RadioButton`

get the ID of `RadioButtons` from the `Main_Activity.xml`:

`RadioButton1`

![image](https://github.com/user-attachments/assets/02c6ac69-8324-4c3a-8c7e-1aacd65154ed)

```kotlin
android:id="@+id/radioButton"
```

`RadioButton2`

![image](https://github.com/user-attachments/assets/0d90a1ff-dfce-421d-a2d5-d51c36633916)

```kotlin
android:id="@+id/radioButton2"
```

`RadioButton3`

![image](https://github.com/user-attachments/assets/da6cf860-15b1-410b-96ee-1023e9d82e90)

```kotlin
android:id="@+id/radioButton3"
```

Then in the `Main_Activity.Kt` , we create a variable and assign the IDs.

```kotlin
    val editText = findViewById<EditText>(R.id.editTextText2)
    
    val amazing = findViewById<RadioButton>(R.id.radioButton)
    val good = findViewById<RadioButton>(R.id.radioButton2)
    val ok = findViewById<RadioButton>(R.id.radioButton3)
```

## `SwitchButton`

![image](https://github.com/user-attachments/assets/cf3f8221-f5e5-4126-9e61-fa1579831da1)

```kotlin
android:id="@+id/switch1"
```

Then in the `Main_Activity.kt`, we create a variable and assign the ID.

```kotlin
    val editText = findViewById<EditText>(R.id.editTextText2)

    val amazing = findViewById<RadioButton>(R.id.radioButton)
    val good = findViewById<RadioButton>(R.id.radioButton2)
    val ok = findViewById<RadioButton>(R.id.radioButton3)

    val round_up_tip = findViewById<Switch>(R.id.switch1)
```

## `Button`

![image](https://github.com/user-attachments/assets/7dcaa095-ad10-4a0a-aa50-2c0f05bfb421)

```kotlin
android:id="@+id/button"
```

Then in the `Main_Activity.kt` , we create a variable and assign the ID:

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)
    }

    val editText = findViewById<EditText>(R.id.editTextText2)

    val amazing = findViewById<RadioButton>(R.id.radioButton)
    val good = findViewById<RadioButton>(R.id.radioButton2)
    val ok = findViewById<RadioButton>(R.id.radioButton3)

    val round_up_tip = findViewById<Switch>(R.id.switch1)

    val calculate = findViewById<Button>(R.id.button)

}
```

# Functionalities

### Button

- this is a syntax example of button, we adapt then implement it in our code.

```kotlin
val myButton: Button = findViewById(R.id.my_button)

myButton.setOnClickListener {
// Get user input from an EditText
    val tip = editText.text.toString()

// Display the input in a Toast message
    Toast.makeText(this, "You entered: $userInput", Toast.LENGTH_SHORT).show()
}
```

our button name is `calculate` , so we interpolated `setOnclickListener{ }` to listen for button input and inside of the curly braces `{ }` are the callback. in which it will execute once the button is pressed.

```kotlin
       val calculate = findViewById<Button>(R.id.button)

        calculate.setOnClickListener {
            //we get the user input from the edit Text by assigning it to a new variable
            val tip = editText.text.toString()

            // Display the input
            Log.d("MyApp", "You entered: $userInput")
        }
```

if we press the button, we will get the `userInput` and log it to our `logcat` for development in order to see if the outputs are as expected.

### Some Changes

- `EditText`

```kotlin
<EditText
        android:layout_marginLeft="10sp"
        android:layout_marginRight="10sp"
        android:id="@+id/editTextText2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="28dp"
        android:autofillHints=""
        android:ems="10"
        android:hint="@string/enter_number"
        android:inputType="numberDecimal"
        android:minHeight="48dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/toolbar"
        tools:ignore="LabelFor,MissingConstraints,VisualLintTextFieldSize" />
```

- `variable val names`

```kotlin
        val userInput = findViewById<EditText>(R.id.editTextText2)

        val amazing = findViewById<RadioButton>(R.id.radioButton)
        val good = findViewById<RadioButton>(R.id.radioButton2)
        val ok = findViewById<RadioButton>(R.id.radioButton3)

        val round_up_tip = findViewById<Switch>(R.id.switch1)

        val calculate = findViewById<Button>(R.id.button)

        calculate.setOnClickListener {
            //we get the user input from the edit Text by assigning it to a new variable
            val tip = userInput.text.toString()

            // Display the input
            Log.d("MyApp", "You entered: $tip")
        }
```

our app can now accept user input!

# `EditText` + `RadioButtons` + `Buttons`

## Implementing the Formula

```kotlin
Tip = Total Bill * Percentage / 100
```

---

we have three choices:

- RadioButton1 = Amazing
- RadioButton2 = Good
- RadioButton3 = Ok

we can use `switch` use case, but we also have to take note of the `switchButton` in which it can be enabled or disabled by the user. we have to add that condition as well, we need a more flexible use case, therefore `if-else` is a good choice (at least for me).

1 ) but first, we have to check that the input is not null:

```kotlin
        if (tip != null) {

				   . . .

            }
```

2 ) we also have to initialize a default value of the service tip percentage to 0:

```kotlin
             var servicePercentage = 0.0
```

3 ) Next, we create our first nested if statement inside the initial if condition. This structure allows us to handle multiple levels of logic:

```kotlin
        if (tip != null) {

                var servicePercentage = 0.0

                if (radioButton1.isChecked) {
                    servicePercentage = 20.0
                }
            }
```

4 ) iterate for the other buttons:

```kotlin
            if (tip != null) {

                var servicePercentage = 0.0

                if (radioButton1.isChecked) { //amazing
                    servicePercentage = 0.20
                } else if (radioButton2.isChecked) { //good
                    servicePercentage = 0.28
                } else if (radioButton3.isChecked) { // ok
                    servicePercentage = 0.15
                }
            }
```

- but, we can use the `when:`

```kotlin
                when {
                    radioButton1.isChecked -> servicePercentage = 0.20 // Amazing
                    radioButton2.isChecked -> servicePercentage = 0.18 // Good
                    radioButton3.isChecked -> servicePercentage = 0.15 // OK
                }
```

5 ) we then implement the formula:

```kotlin
val calculatedTip = tipInput * servicePercentage
```

- you might ask, why is there no divided by 1000 ?
    - Since `servicePercentage` (0.20 for 20%) already represents a percentage in decimal form, there's no need to divide by 100.

### Quick Change

![image](https://github.com/user-attachments/assets/5b588f41-0011-43a2-af67-05c3b44d2388)

- we also have to take note that we are to multiply `tip` to our `servicePercentage`. so we have to make our `tip` to a double:

```kotlin
  val tipInput = userInput.text.toString().toDoubleOrNull()
```

![image](https://github.com/user-attachments/assets/ca021023-a190-44c6-9b95-32c7aeb66239)

### It works — kind of . . .

we have a problem in our `RadioButtons` , it can be checked simultaneously, which is not supposed to:

![image](https://github.com/user-attachments/assets/87e28984-5c66-40ed-b241-cd281710f8b3)

we can fix that by updating out `XML` , by adding `radiobuttongroup` as a parent for our `radiobuttons` and then referencing the ID to our `main_activity.kt` .

- What’s a `radiobuttongroup` ?
    - This wraps the radio buttons and ensures that only one can be selected at a time

### Updating XML:

```kotlin
<RadioGroup
        android:id="@+id/radioGroup"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="16dp">

        <RadioButton
            android:id="@+id/radioButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="@string/amazing_20"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/textView3" />

        <RadioButton
            android:id="@+id/radioButton3"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text="@string/ok_15"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/radioButton2" />

        <RadioButton
            android:id="@+id/radioButton2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text="@string/good_18"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/radioButton" />

        </RadioGroup>
```

### Updating Main.Kt:

```kotlin
       val radioGroupButton = findViewById<RadioGroup>(R.id.radioGroup)
```

```kotlin
                when (radioGroupButton.checkedRadioButtonId ) {
                    R.id.radioButton -> servicePercentage = 0.20 // Amazing
                    R.id.radioButton2 -> servicePercentage = 0.18 // Good
                    R.id.radioButton3 -> servicePercentage = 0.15 // OK
                }
```

---

# `SwitchButtons` + `TextView`

- we can now calculate the tip, with user input and choosing choices from `radiobuttons`. but we are not able to display the output from the app and the switch button has not yet been implemented.

### `TextView`

![image](https://github.com/user-attachments/assets/dea06822-f185-4a1b-a443-51f1b2a240ee)

1 ) we reference first the ID to our `main_activity.kt.`

```kotlin
val tipResult = findViewById<TextView>(R.id.textView5)
```

- then we call the `variable` and assign the value:

```kotlin
   if (tipInput != null) {
                var servicePercentage = 0.0

                when {
                    radioButton1.isChecked -> servicePercentage = 0.20 // Amazing
                    radioButton2.isChecked -> servicePercentage = 0.18 // Good
                    radioButton3.isChecked -> servicePercentage = 0.15 // OK
                }

                // Calculate the tip
                var calculatedTip = tipInput * servicePercentage

                // Check if the "Round Up" switch is enabled
                if (switch1.isChecked) {
                    calculatedTip = kotlin.math.ceil(calculatedTip)
                }

                // Update the TextView with the result
                tipResult.text = "Tip Amount: $calculatedTip"" //THIS ONE

                // Log the result for debugging
                Log.d("MyApp", "Calculated Tip: $calculatedTip") 
            } else {
                // Handle invalid input
                tipAmountTextView.text = "Invalid or empty input"
                Log.d("MyApp", "Invalid or empty tip amount")
            }
```

### `SwitchButton`

- To allow rounding up the result and reverting the process, it's better to round the final result displayed in the `TextView` rather than during the tip calculation:

```kotlin
                if (switchButton.isChecked) {
                    calculatedTip = kotlin.math.ceil(calculatedTip)
                    tipResult.text = "Tip Amount: $calculatedTip"
                }
```

### Additional

- we also have to reset the value of `Tip Amount` , when the input is set back to `null` :

```kotlin
          } else {
                tipResult.text = "Tip Amount: "
                // Handle invalid input
                Toast.makeText(this, "Invalid or empty tip amount", Toast.LENGTH_SHORT).show()
            }
```

# Full Code

### `main_activity.kt` :

```kotlin
package com.example.tipcalculator

import android.annotation.SuppressLint
import android.os.Bundle
import android.util.Log
import android.widget.Button
import android.widget.EditText
import android.widget.RadioButton
import android.widget.RadioGroup
import android.widget.Switch
import android.widget.TextView
import android.widget.Toast
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    @SuppressLint("SetTextI18n", "UseSwitchCompatOrMaterialCode")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)

        val userInput = findViewById<EditText>(R.id.editTextText2)

        val radioGroupButton = findViewById<RadioGroup>(R.id.radioGroup)

        val radioButton1 = findViewById<RadioButton>(R.id.radioButton)
        val radioButton2 = findViewById<RadioButton>(R.id.radioButton2)
        val radioButton3 = findViewById<RadioButton>(R.id.radioButton3)

        val switchButton = findViewById<Switch>(R.id.switch1)

        val calculate = findViewById<Button>(R.id.button)

        val tipResult = findViewById<TextView>(R.id.textView5)

        calculate.setOnClickListener {
            //we get the user input from the edit Text by assigning it to a new variable
            val tipInput = userInput.text.toString().toDoubleOrNull()

            // Display the input
            Log.d("MyApp", "You entered: $tipInput")

            if (tipInput != null) {

                var servicePercentage = 0.0

                when (radioGroupButton.checkedRadioButtonId ) {
                    R.id.radioButton -> servicePercentage = 0.20 // Amazing
                    R.id.radioButton2 -> servicePercentage = 0.18 // Good
                    R.id.radioButton3 -> servicePercentage = 0.15 // OK
                }

                // Calculate the tip
                var calculatedTip = tipInput * servicePercentage

                tipResult.text = "Tip Amount: $calculatedTip"

                if (switchButton.isChecked) {
                    calculatedTip = kotlin.math.ceil(calculatedTip)
                    tipResult.text = "Tip Amount: $calculatedTip"
                }
            } else {
                tipResult.text = "Tip Amount: "
                // Handle invalid input
                Toast.makeText(this, "Invalid or empty tip amount", Toast.LENGTH_SHORT).show()
            }

        }
    }

}
```

### `main_activity.xml` :

```kotlin
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"

    android:id="@+id/coordinatorLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.appcompat.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="?attr/colorPrimary"
        android:elevation="4dp"
        android:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:popupTheme="@style/ThemeOverlay.AppCompat.Light"
        app:title="Tip Time"
        tools:ignore="MissingConstraints" />

    <EditText
        android:layout_marginLeft="10sp"
        android:layout_marginRight="10sp"
        android:id="@+id/editTextText2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="28dp"
        android:autofillHints=""
        android:ems="10"
        android:hint="@string/enter_number"
        android:inputType="numberDecimal"
        android:minHeight="48dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/toolbar"
        tools:ignore="LabelFor,MissingConstraints,VisualLintTextFieldSize" />

    <TextView
        android:id="@+id/textView3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/how_was_the_service"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.045"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/editTextText2" />

    <RadioGroup
        android:id="@+id/radioGroup"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:orientation="vertical"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.056"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView3">

        <RadioButton
            android:id="@+id/radioButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="@string/amazing_20"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/textView3" />

        <RadioButton
            android:id="@+id/radioButton2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text="@string/good_18"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/radioButton" />

        <RadioButton
            android:id="@+id/radioButton3"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text="@string/ok_15"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.04"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/radioButton2" />

    </RadioGroup>

    <Switch
        android:id="@+id/switch1"
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:layout_marginTop="16dp"
        android:minWidth="48dp"
        android:minHeight="48dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.933"
        app:layout_constraintStart_toEndOf="@+id/textView4"
        app:layout_constraintTop_toBottomOf="@+id/radioGroup"
        tools:ignore="NotSibling,UseSwitchCompatOrMaterialXml" />

    <TextView
        android:id="@+id/textView4"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="28dp"
        android:text="@string/round_up_tip"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.05"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/radioGroup" />

    <Button
        android:id="@+id/button"
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="20dp"
        android:layout_marginRight="10dp"
        android:text="CALCULATE"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.526"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView4"
        tools:ignore="HardcodedText,VisualLintButtonSize" />

    <TextView
        android:id="@+id/textView5"
        android:layout_width="293dp"
        android:layout_height="89dp"
        android:layout_marginTop="12dp"
        android:text="@string/tip_amount"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.864"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/button"
        tools:ignore="MissingConstraints,TextSizeCheck" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

# Final Output:

![image](https://github.com/user-attachments/assets/1b9cda76-2685-448b-bbda-0495d738116b)