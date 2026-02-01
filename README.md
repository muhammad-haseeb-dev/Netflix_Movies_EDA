# Netflix Movies & TV Shows Analysis (EDA)

This project performs a detailed **Exploratory Data Analysis (EDA)** on the Netflix Movies & TV Shows dataset. Using Python libraries such as **Pandas, NumPy, Seaborn, and Matplotlib**, we clean, analyze, and visualize the data to uncover trends, patterns, and insights about Netflix content.

## Dataset
The dataset contains **8,807 entries** with 12 columns:
- `show_id` : Unique ID for each title
- `type` : Movie or TV Show
- `title` : Name of the title
- `director` : Director(s) of the title
- `cast` : Cast members
- `country` : Country of production
- `date_added` : Date the title was added to Netflix
- `release_year` : Year of release
- `rating` : Content rating (PG, TV-MA, etc.)
- `duration` : Duration of movie or TV Show episodes
- `listed_in` : Genre(s)
- `description` : Short description of the title

## Key Steps in Analysis
1. **Data Cleaning**  
   - Filled missing categorical values with "Unknown"  
   - Converted `date_added` to datetime and extracted `year_added` and `month_added`  
   - Split `duration` into numeric value and unit  
   - Corrected wrong rating entries  

2. **Exploratory Data Analysis (EDA)**  
   - Movies vs TV Shows distribution  
   - Average duration trends over release years  
   - Content rating analysis by type  
   - Country-wise production analysis  
   - Genre frequency analysis  
   - Yearly and monthly content upload trends  

3. **Insights**
- Movies slightly outnumber TV Shows; TV Show production is growing steadily.  
- Average movie duration increased slightly over the years; TV Show episode lengths are consistent.  
- Most content is rated **TV-MA, PG-13, or TV-14**.  
- **USA** is the top content producer, followed by **India** and **UK**.  
- Drama, Comedy, Documentary, and International Movies dominate Netflix genres.  
- Content uploads peak **mid-year (June–August)** and **year-end (October–December)**, reflecting seasonal strategies.  

## Tools Used
- Python 3  
- Pandas & NumPy (Data cleaning & manipulation)  
- Seaborn & Matplotlib (Data visualization)  

## Conclusion
This analysis provides a clear understanding of Netflix content trends, helping to identify popular genres, countries producing most content, rating distribution, and seasonal content strategies. It can be used for further analytics or recommendation systems.
