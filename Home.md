Welcome to the facebook-traction wiki!

Social media traction is the level of attention or awareness a company is getting for their products or brands on social media. In this research, I obtain Facebook Follower dataset from ThinkNum. The dataset is a daily timeseries that comprises over 300 million timesteps and 17 features.
I’m a proposing a regression model that models the Facebook Follower dataset using Recurrent Neural Network(RNN), specifically, covLSTM2D method,  to forecast a 4-daily talking_about_count attribute from a 7-day lookback period of  historical multivariate data samples that include checkins, were_here_counts, and likes, respectively, as input to the model. My assumption is that the talking_about_count feature is inferred from the input variables, and thus will predict  talking_about_count as the target variable.  
I’m going to extract 26 companies from the dataset based on some criteria on some explanatory variables or features, and create one model for each company. Using Root Mean Square Error (RMSE) metric, I will compare each company’s model predictive capability as well as which companies are the most successful at growing social media traction.

Currently, the following links depicts learning curve and time series plots for one company: Disneyland  
