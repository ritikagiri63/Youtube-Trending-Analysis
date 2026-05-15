🎬 YouTube Trending Analytics Pipeline
📌 Project Overview
The YouTube Trending Analytics Pipeline is an end-to-end data engineering and analytics project built using Azure cloud services and Power BI. The project analyzes trending YouTube video data to generate business insights such as top-performing categories, engagement trends, and channel performance.
This project demonstrates:
•	Data ingestion using Azure Data Factory (ADF)
•	Cloud storage using Azure Data Lake
•	ETL processing and transformation
•	Star schema data modeling
•	Dashboard creation using Power BI
•	Automated workflow orchestration
________________________________________
🛠️ Technologies Used
Technology	Purpose
Azure Data Factory (ADF)	Data ingestion & pipeline automation
Azure Data Lake Storage	Raw and processed data storage
Power BI	Data visualization & dashboard
Kaggle Dataset	Source data
________________________________________
📂 Project Architecture
Kaggle Dataset
       ↓
Azure Data Factory (ADF)
       ↓
Azure Data Lake (Raw Layer)
       ↓
ADF Data Flow (ETL Process)
       ↓
Azure Data Lake (Curated Layer)
                 ↓
Power BI Dashboard
🔄 ETL Workflow
1️⃣ Data Ingestion
•	Dataset collected from Kaggle
•	Data loaded into Azure Data Lake using ADF Copy Activity
2️⃣ Data Cleaning
•	Removed null values
•	Removed duplicate records
•	Converted data types
3️⃣ Data Transformation
•	Calculated engagement rate
•	Extracted date information
•	Category mapping performed
4️⃣ Data Modeling
•	Created Fact and Dimension tables
•	Implemented Star Schema
5️⃣ Data Visualization
•	Created interactive Power BI dashboards
•	Generated business insights
________________________________________
⭐ Features
•	Fully automated data pipeline
•	Cloud-based scalable architecture
•	Interactive dashboard visualizations
•	Business insights generation
•	Real-world data engineering implementation
________________________________________
📊 Dashboard Insights
The Power BI dashboard includes:
•	Top Trending Videos
•	Most Popular Categories
•	Engagement Rate Analysis
•	Views vs Likes Comparison
•	Channel Performance Analysis
•	Time-Based Trending Analysis
________________________________________
🔗 Important Links
📊 Power BI Dashboard
(https://1drv.ms/u/c/600c027341ff3b6a/IQBKfH664gSyQqrC0vzP_NATAeAg-aaa3Fjzu4DT9NYl9Y0?e=Ayhg9w)
________________________________________
☁️ Google Drive Project Files
(https://drive.google.com/drive/folders/1OHQ6OSPPv39w8ImeFFAGaSJy2rO4ELWe?usp=drive_link)
________________________________________
💻 GitHub Repository
(https://github.com/ritikagiri63/Youtube-Trending-Analysis)
________________________________________
📈 Business Insights
•	Entertainment category receives the highest engagement
•	Videos uploaded during peak hours trend faster
•	Higher likes and comments improve trending probability
•	Certain channels dominate trending lists consistently
________________________________________
🚀 Future Enhancements
•	Real-time YouTube API integration
•	Sentiment analysis on comments
•	Machine learning prediction model
•	Live streaming analytics
________________________________________
📜 Conclusion
This project successfully demonstrates a complete cloud-based analytics pipeline using Azure services and Power BI. It showcases practical implementation of ETL, data warehousing, automation, and business intelligence concepts in a real-world scenario.
