# Time Data Prediction Project:

Our world fare full with time-series data which are providing us a useful insights about different things such as the whether, industry machines. <br>
The second one be was my focus on this project, how industries will determine the if their machines failed or not. The prediction determines only if machine is failed now, not in future.

<br><br>

### Project Focus:
The project focused on how to deal, clean, and create features for ML models to predict the state of machines. It interest more in how to deal with time-series data and using suitable ML model instead of analyzing them.

<br><br>

### What Was Done:
**3 Files:** <br>
- Google Colab file - contains basic train to understand how to deal with time-series data -> final results is predictive model for machine fail.
- Databricks file - contains similar code to Colab, but here used Pyspark framework to handle larger dataset than used in Colab with get benefits from windows and partitions.
- Pipeline folder - contains a pipeline for handling the new datasets and creating model can predict fails.

---

# Lessons Learned:
- After testing different ML model in last project and reading some searches that highlights the ensemble learning algorithms can catch the patterns and handle this type better than others. So, I chosen XGBOOST model.
[Search link](https://www.analyticsvidhya.com/blog/2024/01/xgboost-for-time-series-forecasting/)
- Time-series data are sensitive for order, they must arranged with corrected order before doing any process or clean.
- Handling missing values is similar to other data types.
- For creating features for ML model, we needed to fetch some inspections from last records for current record using shift, rolling, and lag by calculate the mean (if data has natural distribution), standard deviation, and median (if data hasn't natural distribution) - Can tell this is The **golden rule** for analysis and predict time-series data.
- Split time-series data carefully and never shuffle them.

---

# Future Implementation:
Creating model that predict the future fails of machine. <br>
Hint: Can implement that using `shift(-n)`, which -n here means negative number that will fetch next record from current one.

---

# About Data:

**Important Warning Note:** <br>
The is fake, created using AI for learning and training purpose.

---

# Platforms and Tools Used:

- Google Colab.
- Databricks.
- Pyspark.
- Gemini AI - for learning and creating fake data.
- Claude AI - for arrange data pipeline based on instructions and codes written.





