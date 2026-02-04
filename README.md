// Android Kotlin app skeleton for university progress // MainActivity.kt package com.example.progres

import android.os.Bundle import androidx.appcompat.app.AppCompatActivity import android.widget.*

class MainActivity : AppCompatActivity() { override fun onCreate(savedInstanceState: Bundle?) { super.onCreate(savedInstanceState) setContentView(R.layout.activity_main)

val td = findViewById<EditText>(R.id.td)
    val tp = findViewById<EditText>(R.id.tp)
    val exam = findViewById<EditText>(R.id.exam)
    val result = findViewById<TextView>(R.id.result)
    val progress = findViewById<ProgressBar>(R.id.progressBar)
    val calc = findViewById<Button>(R.id.calculate)

    calc.setOnClickListener {
        val tdVal = td.text.toString().toFloatOrNull() ?: 0f
        val tpVal = tp.text.toString().toFloatOrNull() ?: 0f
        val examVal = exam.text.toString().toFloatOrNull() ?: 0f

        val moyenne = (tdVal * 0.2f) + (tpVal * 0.2f) + (examVal * 0.6f)
        result.text = "Moyenne : $moyenne"
        progress.progress = moyenne.toInt()
    }
}

}

/* activity_main.xml (layout) <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
android:orientation="vertical"
android:padding="20dp"
android:layout_width="match_parent"
android:layout_height="match_parent">

<EditText android:id="@+id/td" android:hint="TD" android:inputType="numberDecimal" />
<EditText android:id="@+id/tp" android:hint="TP" android:inputType="numberDecimal" />
<EditText android:id="@+id/exam" android:hint="Exam" android:inputType="numberDecimal" />

<Button android:id="@+id/calculate" android:text="Calculer" />

<ProgressBar
    android:id="@+id/progressBar"
    style="?android:attr/progressBarStyleHorizontal"
    android:max="20" />

<TextView android:id="@+id/result" android:textSize="18sp" />

</LinearLayout>
*/
