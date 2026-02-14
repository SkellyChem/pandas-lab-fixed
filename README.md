[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/NIRc6gdA)
[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/XtCLjHG8)
# Lab 4: Pandas

### **Submission**: Answer all questions below. To submit, please commit all code in the code.ipynb file and include your solutions to the questions in the solutions.txt file.

## Flights Data 

In the **Flights** directory there are several datasets containing information about fights
departing from the New York City area during the year 2013.  Origin airports included are LaGuardia Airport (LGA), John F. Kennedy International Airport (JFK) and Newark Liberty International Airport (EWR).  See the file *data-info.md* or *data-info.pdf* for information about the variables
in each of the datasets.   

Answer the questions below. 

#### Questions using only the *flights.csv* dataset:

1.  How many entries are in the dataset? 
2.  Which variable(s) has/have the most missing values?  How many missing values are there for this variable?
3.  What is the average `air_time` for the flights in the dataset?  
4.  How many unique `dest`s (destinations) are in the dataset?  
5.  What are the five most common destinations for the flights in the dataset?
6.  What is the maximum `distance` flown in the dataset? 
7.  How many flights in the dataset flew the maximum `distance`?  
8.  Create a variable that indicates whether or not a flight was cancelled based on whether or not the `air_time` variable is missing. 
      * a.  What month has the highest proportion of cancelled flights?  What is that proportion?
      * b.  What month has the lowest proportion of cancelled flights?  What is that proportion?
      * c.  What origin has the highest proportion of cancelled flights?  What is that proportion?
      * d.  What origin has the lowest proportion of cancelled flights? What is that proportion?
9.  Which date has the largest average arrival delay (`arr_delay`)?  What is that average?
10.  Each plane in the dataset has a unique `tailnum`.  
      * a.  What is the `tailnum` of the most common plane in the dataset? 
      * b.  How many times is it in the dataset? 
      * c.  What is the average `distance` that the plane traveled?  
      * d.  What is the most common route (origin to destination) traveled for this plane? 

#### Questions that require information from one or more other datasets in the **Flights** folder:

11. How many planes have a missing date of manufacture?
12. What is the oldest plane that flew from New York City airports in 2013?
13. What is the correlation coefficient between the number of seats on a plane and the *average* distance it traveled?
14. How many *days* had precipitation in the New York area in 2013? (That is, how many days had precipitation at at least one of the airports in the dataset at least one of the hours.)
15. Using only days with precipitation greater than zero, what is the correlation between precipitation and average minutes of departure delay?
16. In 2013, how many flights from New York on days with precipitation > 0 were done using Boeing aircrafts? 
