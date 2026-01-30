# Job-Assignment-
Interview assignment question 

Question no 1:-Write a function validate_data(data) that checks if a list of dictionaries (e.g., [{"name": "Alice", "age": 30}, {"name": "Bob", "age": "25"}]) contains valid integer values for the "age" key. Return a list of invalid entries.
Answer:-
def validate_data(data):
    Validates a list of dictionaries, checking if 'age' is an integer.
    Returns a list of dictionaries with invalid or missing 'age' values.
    invalid_entries = []
    for entry in data:
        if "age" not in entry or not isinstance(entry["age"], int):
            invalid_entries.append(entry)
            
return invalid_entries

data_list = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": "25"}, {"name": "Charlie"}]
invalid = validate_data(data_list)
print(invalid) 
Output: [{'name': 'Bob', 'age': '25'}, {'name': 'Charlie'}]



Question 2 :-Create a decorator @log_execution_time that logs the time taken to execute a function. Use it to log the runtime of a sample function calculate_sum(n) that returns the sum of numbers from 1 to n.
Answer :-
import time
from functools import wraps
def log_execution_time(func):
    """A decorator that logs the execution time of a function."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        execution_time = end_time - start_time
        print(f"'{func.__name__}' executed in {execution_time:.4f} seconds")
        return result
    return wrapper

@log_execution_time
def calculate_sum(n):
    """Calculates the sum of numbers from 1 to n."""
    total = 0
    for i in range(1, n + 1):
        total += i
    time.sleep(0.1) 
    return total

n_value = 100000
sum_result = calculate_sum(n_value)
print(f"The sum of numbers from 1 to {n_value} is: {sum_result}")


Question no 3 :-A dataset has missing values in the "income" column. Write code to:
1. Replace missing values with the median if the data is normally distributed.
2. Replace with the mode if skewed.
Use Pandas and a skewness threshold of 0.5.
Answer :-
importtndas as pd
imimporttnumpys np

def impute_income_missing_values(df, column_name="income", skew_threshold=0.5):
 
Imputes missing values in the 'income' column with median if normally distributed
    or mode if skewed, based on a skewness threshold.

Args:
        df (pd.DataFrame): The input DataFrame.
        column_name (str): The name of the column to impute.
        skew_threshold (float): The threshold for skewness to determine distribution type.

Returns:
        pd.DataFrame: The DataFrame with imputed 'income' column.
    
skew_value = df[column_name].skew(skipna=True)
    print(f"Skewness of '{column_name}': {skew_value}")

    
if abs(skew_value) < skew_threshold:
        imputation_value = df[column_name].median(skipna=True)
        imputation_method = "median"
    else:
      
imputation_value = df[column_name].mode()[0]
        imputation_method = "mode"
    
print(f"Imputing missing values with {imputation_method}: {imputation_value}")
df[column_name].fillna(imputation_value, inplace=True)
    
return df

data = {
    'income': [30000, 40000, 50000, np.nan, 20000, 100000, np.nan, 35000, 45000, 60000, 200000],
    'age': [25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75]
}
df = pd.DataFrame(data)

print("Original DataFrame:")
print(df)
print("-" * 30)
df_imputed = impute_income_missing_values(df.copy(), column_name="income")
print("-" * 30)
print("DataFrame after imputation:")




Question 4 :- Clean a text column in a DataFrame by:
1. Converting to lowercase.
2. Removing special characters (e.g., !, @).
3. Tokenizing the text.
Answer :-
print(df_imimputed
import pandas as pd
import re
import nltk
from nltk.tokenize import word_tokenize
try:
    nltk.data.find('tokenizers/punkt')
except nltk.downloader.DownloadError:
    nltk.download('punkt', quiet=True)

def clean_and_tokenize(text):
    if isinstance(text, str):
        text = text.lower()
        text = re.sub(r'[^a-z0-9\s]', '', text)
        return tokens
    return [] 

data = {'text_column': ['HeLLo!! @World 123', 'Another test... string!', 'Just a string.']}
df = pd.DataFrame(data)

print("Original DataFrame:")
print(df)
print("-" * 30)

df['cleaned_tokens'] = df['text_column'].apply(clean_and_tokenize)

print("\nDataFrame with Cleaned Tokens:")
print(df)


Question 5 :- Use GridSearchCV to find the best max_depth (values: [3, 5, 7]) and n_estimators (values: [50, 100]) for a Random Forest classifier.
Answer :-
import pandas as pd
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.datasets import make_classification

X, y = make_classification(n_samples=100, n_features=20, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)


param_grid = {
    'max_depth': [3, 5, 7],
    'n_estimators': [50, 100]
}

rf = RandomForestClassifier(random_state=42)

for classification
grid_search = GridSearchCV(
    estimator=rf,
    param_grid=param_grid,
    cv=5,
    scoring='accuracy',
    verbose=1,
    n_jobs=-1 


grid_search.fit(X_train, y_train)

print(f"Best parameters found: {grid_search.best_params_}")
print(f"Best cross-validation score: {grid_search.best_score_:.4f}")

best_rf = grid_search.best_estimator_
test_score = best_rf.score(X_test, y_test)
print(f"Test set score of the best model: {test_score:.4f}")



Question 6 :- Implement a custom metric weighted_accuracy where class 0 has a weight of 1 and class 1 has a weight of 2.
Answer :- 
import numpy as np
from sklearn.metrics import accuracy_score

def custom_weighted_accuracy(y_true, y_pred):
    """
    Calculates weighted accuracy where class 0 has a weight of 1 
    and class 1 has a weight of 2.
    """
    weights = {0: 1, 1: 2}
    correct_predictions = (y_true == y_pred)

sample_weights = np.array([weights[label] for label in y_true])
   
weighted_correct = np.sum(correct_predictions * sample_weights)
    
total_weighted_samples = np.sum(sample_weights)
   
weighted_accuracy = weighted_correct / total_weighted_samples
    
return weighted_accuracy

y_true = np.array([0, 1, 0, 0, 1, 1])
y_pred = np.array([0, 0, 0, 1, 1, 1])

accuracy = custom_weighted_accuracy(y_true, y_pred)
print(f"Custom Weighted Accuracy: {accuracy}")



Question 7 :- Use TensorFlow/Keras to create an image augmentation pipeline with random rotations (±20 degrees), horizontal flips, and zoom (0.2x).
Answer :-
import tensorflow as tf
from tensorflow.keras import layers, Sequential

data_augmentation = Sequential([
    layers.RandomRotation(factor=20/360),
    layers.RandomFlip("horizontal"), 
    layers.RandomZoom(height_factor=0.2, width_factor=0.2),
], name="data_augmentation")



Question 8 :- Implement an EarlyStopping callback that stops training if validation loss doesn’t improve for 3 epochs and restores the best weights.
Answer :-
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense


early_stopping_callback = tf.keras.callbacks.EarlyStopping(
    monitor='val_loss',     
    patience=3,             
    restore_best_weights=True

model = Sequential([
    Dense(64, activation='relu', input_shape=(10,)),
    Dense(32, activation='relu'),
    Dense(1, activation='sigmoid')
])

model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])



Question 9 :- Use the Gemini API to generate a response in JSON format for the query: "List 3 benefits of Python for data science." Handle cases where the response isn’t valid JSON.
Answer :-
  "benefits": [
    {
      "benefit": "Extensive Libraries and Frameworks",
      "description": "Python boasts a rich ecosystem of libraries specifically designed for data science, such as NumPy for numerical calculations, Pandas for data manipulation, and Scikit-learn for machine learning. These tools simplify complex tasks and allow data scientists to perform operations with only a few lines of code, rather than coding from scratch."
    },
    {
      "benefit": "Simplicity and Readability",
      "description": "Python features a simple, intuitive syntax that emphasizes readability, often mirroring English. This lowers the learning curve for beginners and allows developers to focus on problem-solving rather than language complexities, which in turn simplifies code writing, reading, debugging, and maintenance."
    },
    {
      "benefit": "Versatility and Strong Community Support",
      "description": "As a general-purpose language, Python can be used for a wide range of applications beyond data science (e.g., web development, automation, AI). This versatility is supported by a


      
Question 10 :- Write a prompt to summarize a news article into 2 sentences. If the summary exceeds 50 words, truncate it to the nearest complete sentence.
Answer:-
Here is a prompt designed to summarize a news article into exactly two sentences, with a constraint to truncate at the nearest sentence boundary if the 50-word limit is exceeded: 
Prompt: 
"Summarize the following news article in exactly two sentences. The summary must be under 50 words total; if it exceeds this limit, truncate it at the end of the last complete sentence that fits within the limit. Focus only on the main, objective facts.[Paste Article Here]" Example of how this prompt works: 

• Article: [A 300-word article about a company releasing a new phone with AI features.] 
• Output: Company X announced its new smartphone featuring advanced AI capabilities and a faster processor. The device will be available for pre-order next week starting at $999. 

Why this prompt works: 

• "Exactly two sentences": Forces concise synthesis. 
• "Under 50 words... truncate": Ensures brevity and enforces the strict length constraint. 
• "Objective facts": Ensures the summary is not biased. [1, 2, 3, 4, 5]  
