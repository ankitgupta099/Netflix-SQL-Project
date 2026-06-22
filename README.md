# Netflix-SQL-Project
#  Netflix Content Analysis — SQL Project

A data analysis project using **PostgreSQL** to explore and extract business insights from a Netflix dataset containing 8000+ records.

---

##  Project Overview

This project answers real-world business questions about Netflix content using SQL queries. It covers content distribution, ratings, genres, country-wise analysis, and actor appearances.

---

##  Tools & Technologies

- **Database:** PostgreSQL
- **Concepts Used:** CTEs, Window Functions, String Functions, Aggregations, Date Functions, CASE-WHEN

---

##  Business Problems Solved (15 Queries)

| # | Question |
|---|----------|
| 1 | Count the number of Movies vs TV Shows |
| 2 | Find the most common rating for Movies and TV Shows |
| 3 | List all movies released in a specific year (2020) |
| 4 | Find the top 5 countries with the most content on Netflix |
| 5 | Identify the longest movie |
| 6 | Find content added in the last 5 years |
| 7 | Find all movies/TV shows by director 'Rajiv Chilaka' |
| 8 | List all TV shows with more than 5 seasons |
| 9 | Count the number of content items in each genre |
| 10 | Find top 5 years with highest average content release in India |
| 11 | List all movies that are documentaries |
| 12 | Find all content without a director |
| 13 | Find how many movies actor 'Salman Khan' appeared in last 10 years |
| 14 | Find the top 10 actors with highest appearances in Indian content |
| 15 | Categorize content as 'Good' or 'Bad' based on keywords in description |

---

##  Key SQL Concepts Used

- **CTEs (Common Table Expressions)** — for multi-step queries like finding most common rating
- **Window Functions** — `RANK() OVER (PARTITION BY ...)` for ranking within groups
- **String Functions** — `UNNEST()`, `STRING_TO_ARRAY()`, `SPLIT_PART()` to parse multi-value columns
- **Date Functions** — `TO_DATE()`, `EXTRACT()`, `CURRENT_DATE` for time-based filtering
- **ILIKE** — for case-insensitive text search
- **CASE-WHEN** — for content categorization logic

---

##  Dataset

The dataset contains the following columns:

| Column | Description |
|--------|-------------|
| show_id | Unique ID for each title |
| type | Movie or TV Show |
| title | Name of the content |
| director | Director name |
| casts | Cast members |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Year of release |
| rating | Content rating (e.g., PG-13, TV-MA) |
| duration | Duration in minutes or seasons |
| listed_in | Genre categories |
| description | Short description |

---

##  How to Run

1. Create the `netflix` table using the schema provided in `netflix_schema.sql`
2. Import the dataset (CSV) into PostgreSQL
3. Run any query from `netflix_queries.sql`

---

##  Connect

Made by **[Ankit Kumar]**  
[[LinkedIn Profile Link](https://www.linkedin.com/in/ankit-gupta-237842322/)]
