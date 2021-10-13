Objective:

* To create a dashboard that displays net sales for the past 30 days with Location filters and meal time (breakfast / lunch / dinner)

In the Restaurant365 platform, you are able to connect to the tables by using OData connection.

There are two tables that will be used for this dashboard. Sales - which contains the Net Sales, date, and location. Because the location is stored in a GUID form, a connection has to be made to the location table - which lists the location name and it's GUID.

