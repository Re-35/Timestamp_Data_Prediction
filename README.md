# Time Data Prediction Project:

Our world fare full with time-series data which are providing us a useful insights about different things such as the whether, industry machines. <br>
The second one be was my focus on this project, how industries will determine the if their machines failed or not. The prediction in this project determines if machine is failed now, and in the future for for updates on this project.
<br>
Project was done on November 2026, and updated late in December 2026.

<br><br>

### Project Focus:
The project focused on how to deal, clean, and create features for ML models to predict the state of machines. It interest more in how to deal with time-series data and using suitable ML model instead of analyzing them.

<br><br>

### What Was Done:
**3 Files:** <br>
- Google Colab `Prediction_Timestamp.ipynb` - contains basic train to understand how to deal with time-series data -> final results is predictive model for machine fail.
- Databricks `Pyspark_Prediction_Timestamp.ipynb` - contains similar code to Colab, but here used Pyspark framework to handle larger dataset than used in Colab with get benefits from windows and partitions -> final results is predictive model for machine fail.
- Pipeline ZIP folder `Predictive_Pipeline` - contains a pipeline for handling the new datasets and creating model can predict fails.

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

# Updates on Project:

[12/15/2026] <br>
Added new file called: **Prediction_Timestamp_Future** that contains at last cells new model that predict future fail of machine (if machine will fail on next hour?) <br>
The future predict was implemented by adding new feature called: `future_fail_1h` that compare the next 6 records from current record to see if it has fail on one if them or not, if happened, then it put 1 (machine if failed in next records). <br>
**Note:** The reason of choosing 6 shifts because the data were recorded at each 10 mins ( 6 x 10 = 60 = 1 hour).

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





