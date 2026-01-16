title - risk calculation using Gaussian copula method

Overview - The code files automate the risk calculation of any given dataset. In the code file, car-dataset is used to run the code. it have car purchasing details, encoded data having columns gender, age, salary level, and whether purchased or not. The dataset has 1000 records for demonstration purposes.

Code information - GaussianCopula.py contains all the calculations, and the database_access.py file contains all the database accesses needed to run GaussianCopula.py 

Database information - https://drive.google.com/file/d/1tfJ751veUIygoadyTj5zDm77ndlVhOdw/view?usp=sharing file contains a running database backup. This can be used to run the code

How to configure - 
1. Create a folder in a known location (example  D:/abc folder)
2. Copy the code files to this folder
3. Install Python and PostgreSQL latest versions
4. Create a database in PostgreSQL and restore the database backup file found in https://drive.google.com/file/d/1tfJ751veUIygoadyTj5zDm77ndlVhOdw/view?usp=sharing
5. Edit the batabase_access.py file and give dabase name, password, and user name to access the database.
6. Execute GaussianCopula.py file (the dataset is car-data, you can open datasetMeta table and find names of the other datasets)
7. testCalc111.xlxs file created in the abc folder will have all the calculated probabilities and uniqueness in the calCountAfter column the accuracy of the calculation 

