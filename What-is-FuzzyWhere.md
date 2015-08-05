When you make a query to a database you usually use precise conditions to obtain a row set that satisfice these conditions, let’s say you wish to obtain a set of hotels that are cheap, according to your preference you will make a SQL query like `SELECT * FROM hotels WHERE price < 30`, wouldn’t it be nice if you could just write `SELECT * FROM hotels WHERE price = cheap`. 
[SQLf](https://en.wikipedia.org/wiki/SQLf) is an extension of SQL that allows you to do exactly that and much more, all based on the theory of fuzzy sets and fuzzy relations. 

### FuzzyWhere, an implementation of SQLf for ActiveRecord

`FuzzyWhere` intends to bring the SQLf proposal to `ActiveRecord` and allow you to do operations as:

```ruby
Hotel.fuzzy_where(price: :cheap) 
Sensor.fuzzy_where(temperature: :hot, installation: :old)
Employee.fuzzy_where(age: :aprox_34_years, height: :tall, weight: :heavy, salary: :regular_salary)
```


