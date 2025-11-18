# KNN Based Book Recommendation System

A Book Recommendation System built using **Collaborative Filtering** with the **K-Nearest Neighbors (KNN)** algorithm.  
This project uses the **Book-Crossing dataset**, which includes user ratings, book details, and user information.  
The system recommends books to users based on similarity with other users’ preferences.

---

##  Dataset Used
This project uses **three datasets** from the Book-Crossing dataset:

- **BX-Book-Ratings.csv** – Contains user ratings for books  
- **BX-Users.csv** – Contains user demographic information  
- **BX-Books.csv** – Contains book metadata (title, author, publisher, etc.)

---

##  Project Workflow

### 1. **Import Libraries**
Load necessary Python libraries such as NumPy, Pandas, Matplotlib, SciPy, and Scikit-learn.

### 2. **Read the Data**
Load the three CSV datasets and perform initial inspections.

### 3. **Data Visualization**
- Distribution of ratings  
- Most popular books  
- Active users  
- Books with highest number of ratings  

### 4. **Collaborative Filtering Using KNN**
- Filter out users who have rated a certain minimum number of books  
- Select books with enough ratings  
- Create a **user-item matrix**  
- Apply **K-Nearest Neighbors** using cosine similarity

### 5. **Implementing KNN**
- Use the trained model to find similar books

- Generate top-N book recommendations  

