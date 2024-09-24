Welcome to the Android-JAVA wiki!

### Wiki: Register and Login in Android Using SQLite

#### Overview
This guide provides step-by-step instructions on implementing **user registration** and **login functionality** in an Android application using an **SQLite** database.

#### Table of Contents
- [Prerequisites](#prerequisites)
- [SQLite Database Setup](#sqlite-database-setup)
- [User Registration](#user-registration)
- [User Login](#user-login)
- [Best Practices](#best-practices)

---

### Prerequisites

1. **Android Studio** installed with the latest SDK.
2. **Basic knowledge** of Android development and SQLite.
3. **Android permissions**: Ensure you have the `WRITE_EXTERNAL_STORAGE` and `READ_EXTERNAL_STORAGE` permissions if the database is stored externally.
   
### SQLite Database Setup

#### Step 1: Create a Database Helper Class

In your Android project, create a class called `DatabaseHelper` extending `SQLiteOpenHelper`. This class will manage database creation and version management.

```java
public class DatabaseHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "UserDatabase.db";
    private static final int DATABASE_VERSION = 1;
    
    // Table and Columns
    private static final String TABLE_USERS = "users";
    private static final String COLUMN_ID = "id";
    private static final String COLUMN_USERNAME = "username";
    private static final String COLUMN_PASSWORD = "password";

    // SQL command for creating table
    private static final String TABLE_CREATE = 
        "CREATE TABLE " + TABLE_USERS + " (" +
        COLUMN_ID + " INTEGER PRIMARY KEY AUTOINCREMENT, " +
        COLUMN_USERNAME + " TEXT NOT NULL, " +
        COLUMN_PASSWORD + " TEXT NOT NULL);";

    public DatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(TABLE_CREATE);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE_USERS);
        onCreate(db);
    }
}
```

This sets up a simple SQLite database with a `users` table, having columns `id`, `username`, and `password`.

### User Registration

#### Step 2: Register Function

Add a function to the `DatabaseHelper` class to insert new users into the database.

```java
public boolean registerUser(String username, String password) {
    SQLiteDatabase db = this.getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(COLUMN_USERNAME, username);
    values.put(COLUMN_PASSWORD, password);

    // Insert user data
    long result = db.insert(TABLE_USERS, null, values);
    db.close();

    // If the insert is successful, `result` will not be -1
    return result != -1;
}
```

#### Step 3: Register Activity

Create an `Activity` to handle user registration. The user enters a username and password, which is then stored in the SQLite database.

```java
public class RegisterActivity extends AppCompatActivity {

    EditText etUsername, etPassword;
    Button btnRegister;
    DatabaseHelper dbHelper;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_register);

        etUsername = findViewById(R.id.etUsername);
        etPassword = findViewById(R.id.etPassword);
        btnRegister = findViewById(R.id.btnRegister);
        dbHelper = new DatabaseHelper(this);

        btnRegister.setOnClickListener(v -> {
            String username = etUsername.getText().toString();
            String password = etPassword.getText().toString();

            if (dbHelper.registerUser(username, password)) {
                Toast.makeText(this, "Registration Successful", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(this, "Registration Failed", Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### User Login

#### Step 4: Verify Login Credentials

Add a method to the `DatabaseHelper` class to validate user login details.

```java
public boolean checkUser(String username, String password) {
    SQLiteDatabase db = this.getReadableDatabase();
    String[] columns = { COLUMN_ID };
    String selection = COLUMN_USERNAME + " = ? AND " + COLUMN_PASSWORD + " = ?";
    String[] selectionArgs = { username, password };

    Cursor cursor = db.query(TABLE_USERS, columns, selection, selectionArgs, null, null, null);
    int count = cursor.getCount();
    cursor.close();
    db.close();

    return count > 0; // Returns true if user exists
}
```

#### Step 5: Login Activity

Create an `Activity` to handle user login. The app verifies the user credentials against the SQLite database.

```java
public class LoginActivity extends AppCompatActivity {

    EditText etUsername, etPassword;
    Button btnLogin;
    DatabaseHelper dbHelper;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

        etUsername = findViewById(R.id.etUsername);
        etPassword = findViewById(R.id.etPassword);
        btnLogin = findViewById(R.id.btnLogin);
        dbHelper = new DatabaseHelper(this);

        btnLogin.setOnClickListener(v -> {
            String username = etUsername.getText().toString();
            String password = etPassword.getText().toString();

            if (dbHelper.checkUser(username, password)) {
                Toast.makeText(this, "Login Successful", Toast.LENGTH_SHORT).show();
                // Proceed to next screen (e.g., home activity)
            } else {
                Toast.makeText(this, "Invalid Credentials", Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### Best Practices

- **Hash passwords**: Always hash and salt passwords before storing them in the database using algorithms like `SHA-256` or `bcrypt`.
- **Input validation**: Ensure input fields are validated, e.g., non-empty, valid email format (if applicable), and password length.
- **Security considerations**: Protect the SQLite database from unauthorized access using **SQLCipher** for encryption.

---

### Conclusion

By following this guide, you can implement a basic user registration and login system using SQLite in Android. You can further enhance it with password hashing, input validation, and encryption to secure user data.
