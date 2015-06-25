# Fuzzy Where, an implementation of SQLf for ActiveRecord

When you make a query to a database you usually use precise conditions to obtain a row set that satisfice these conditions, let’s say you wish to obtain a set of hotels that are cheap, according to your preference you will make a SQL query like SELEC * FROM hotels WHERE price < 30, wouldn’t it be nice if you could just write SELEC * FROM hotels WHERE price = cheap. 
SQLf is an extension of SQL that allows you to do exactly that and much more, all based on the theory of fuzzy sets and fuzzy relations. 

We don’t intend to show here all the specifications given by SQLf, you can refer to the works of Pivet and Bosc for that, let’s just assume for the moment that SQLf allows you to use fuzzy predicates in your WHERE conditions. 
For example, let’s assume the table employee with the following data: 

| Id  | Name     | Age  | Height  | Weight  | Salary  |
| --: | :------- | ---: | ------: | ------: | ------: |
| 1   | Ann Tao  | 40   | 168     | 58      | 1250    |
| 2   | Car Son  | 31   | 200     | 100     | 1500    |
| 3   | Kal Hil  | 33   | 183     | 92      | 500     |
| 4   | Ken Cha  | 36   | 171     | 90      | 1250    |
| 5   | Gus Mal  | 37   | 180     | 95      | 850     |
| 6   | Liz Yun  | 38   | 55      | 61      | 1000    |
| 7   | Cho Pin  | 32   | 165     | 65      | 750     |
| 8   | Rod Bin  | 34   | 192     | 120     | 500     |
| 9   | Tez Mum  | 35   | 175     | 110     | 1000    |
| 10  | Lor Ips  | 42   | 170     | 65      | 750     |

And the following query: 
```SQL
SELECT * FROM employee WHERE age=aprox_34_years and height=tall and weight=heavy and salary=regular_salary  
```

And its equivalent on FuzzyWhere

```ruby
Employee.fuzzy_where(age: :aprox_34_years, height: :tall, weight: :heavy, salary: :regular_salary)
```

with these fuzzy predicates defined as:

```yaml
aprox_34_years:
  min:   30
  core1: 32
  core2: 36
  max:   38
tall:
  min:   100
  core1: 200
  core2: infinite
  max:   infinite
heavy:
  min:   80
  core1: 120
  core2: infinite
  max:   infinite
regular_salary:
  min:   750
  core1: 1000
  core2: 1500
  max:   1750
```

Will produce the following query:

```SQL
SELECT * FROM "employees" WHERE ("employees".age > 30) AND ("employees".age < 38) AND ("employees".height > 100) AND ("employees".weight > 80) AND ("employees".salary > 750) AND ("employees".salary < 1750)
```

And make the following calculations:

| Id  | aprox_34_years | tall | heavy | regular_salary | final |
| :-: | :------------- | :--- | :---- | :------------- | :---  |
| 1   | 0              | 0.68 | 0     | 1              | 0     |
| 2   | 0.5            | 1    | 0.5   | 1              | 0.5   |
| 3   | 1              | 0.83 | 0.3   | 0              | 0     |
| 4   | 1              | 0.71 | 0.25  | 1              | 0.25  |
| 5   | 0.5            | 0.8  | 0.375 | 0.4            | 0.375 |
| 6   | 0              | 0    | 0     | 1              | 0     |
| 7   | 1              | 0.65 | 0     | 0              | 0     |
| 8   | 1              | 0.92 | 1     | 0              | 0     |
| 9   | 1              | 0.75 | 0.75  | 1              | 0.75  |
| 10  | 0              | 0.7  | 0     | 0              | 0     |


To finally return these record from the database with the membership degree

| Id  | final |
| :-: | :---  |
| 9   | 0.75  |
| 2   | 0.5   |
| 5   | 0.375 |
| 4   | 0.25  |
