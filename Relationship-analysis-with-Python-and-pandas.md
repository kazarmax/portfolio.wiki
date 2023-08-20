## Project description and goal

#### Audience
Product owners and product managers of product development teams.

#### Pain and problem
Product owners and product managers needed to understand how many calendar days it would take to develop a new feature. 

The problem was that developers gave estimates in abstract story points (for example, 1sp, 5sp, 9sp) and it was not clear how to convert it to calendar days. The common approach was to multiply story points by the coefficient of 2 or 3, but the accuracy suffered much.

#### Solution
Based on the problem description, I came up with the following solution:
* Analyze the relationship between development team estimates in abstract story points and real calendar days based on historical data stored in the issue tracking system (Jira).
* Provide opportunity to forecast calendar days and completion date for feature development having story points estimate as input.

## Data
Historical data with development team project statistics from issue tracking system (Jira) obtained via API.

## Used tools
* Jupyter notebook
* Python
* Python libraries:
  * pandas
  * numpy
  * jira
  * OrderedDict
  * dateutil.parser
  * datetime
  * plotly.graph_objects
  * math
  * IPython.core.display

## Source file with analysis in Jupyter notebook 
[The Jupyter Notebook file](https://github.com/kazarmax/portfolio/blob/main/Python/pandas_analysis_project.ipynb)

## Outcome
Received insights from this analysis helped product owners, product managers, and product development teams:
* Optimize processes and improve forecasting accuracy from 50% to 84%.
* Calculate project due date with required accuracy using story point estimate as input.
* Understand relationship between abstract estimates in story points and calendar days.
