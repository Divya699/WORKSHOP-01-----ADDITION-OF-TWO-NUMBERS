
# WORKSHOP 01 – ADDITION OF TWO NUMBERS

# AIM
To develop an Android application that accepts two numbers from the user and displays their sum.

## SOFTWARE REQUIREMENTS
- Android Studio
- Java
- XML
- Android SDK
- Windows Operating System

## ALGORITHM
1. Open Android Studio and create a new Android project.
2. Create two input fields to get two numbers from the user.
3. Create an **Add** button.
4. Read the two numbers entered by the user.
5. Add the two numbers using the addition operator.
6. Display the calculated sum in the result field.
7. Run the application and verify the output.

## PROGRAM

## activity_main.xml

```

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="30dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Addition of Two Numbers"
        android:textSize="24sp"
        android:textStyle="bold"
        android:layout_gravity="center"
        android:layout_marginBottom="30dp"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter first number"
        android:inputType="number"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter second number"
        android:inputType="number"/>

    <Button
        android:id="@+id/addButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ADD"
        android:layout_marginTop="20dp"/>

    <EditText
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Result"
        android:inputType="number"
        android:focusable="false"
        android:layout_marginTop="20dp"/>

</LinearLayout>

```

## MainActivity.java

```
package com.example.workshop1;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2, result;
    Button addButton;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        result = findViewById(R.id.result);
        addButton = findViewById(R.id.addButton);

        addButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                int n1 = Integer.parseInt(num1.getText().toString());
                int n2 = Integer.parseInt(num2.getText().toString());

                int sum = n1 + n2;

                result.setText(String.valueOf(sum));
            }
        });
    }
}
```

## OUTPUT

<img width="1907" height="1009" alt="image" src="https://github.com/user-attachments/assets/e854a195-4489-4f51-a6ad-451bab0c08e1" />

<img width="1907" height="1014" alt="Screenshot 2026-12-02 212853" src="https://github.com/user-attachments/assets/b2ed2126-2981-4c4a-9055-1047d2835865" />

## RESULT
Thus, the Android application for **Addition of Two Numbers** was successfully developed and executed. The application accepts two numbers and displays their sum correctly.
