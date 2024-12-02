# CS162 Tech Interview

In week 15 we are scheduling tech interviews with all students.
Each tech interview will be an oral, one-on-one with your professor.
In total this interview will be 30 minutes, however, time has been
allocated for both an initial getting ready / setup period, and there will be
a short period after the interview where comments and grades will be recorded.
In total this means the interview will have about 20 minutes of content.

One way to think about this interview is that you are coming to
answer 4 prep assessment polls in person.
The necessity of this interview has been raised by previous classes.
Several students have mentioned independently that they had worked through
all the modules separately, but without having something to make them look
at previous modules, they had not integrated everything into a coherent whole.

During the interview no AI tools are allowed. Please don't search the internet
while trying to solve the problem. Instead, talk to your professor, and let
them know what you are thinking. Where possible we will lightly guide you to
an answer, eg. "hmm, no I don't think that this is an issue with the imports
or with a version dependency, but maybe it has something to do with syntax".

## Logistics

### Appointment slots

Dependent on professor availability, appointment slots for Week 15 Tues-Fri,
will be announced. Students can sign up for those slots, and individualized
classes will be created solely for that student and prof.

### Rough timeline

- The first 5 minutes will be about settling in, and ensuring that there are no
  tech issues. (Please make sure you can take the interview in a quiet place, with
  a good internet connection).
- The next 20 minutes will be the meat of the interview. The professor will start
  a 20 min timer, and the aim will be to answer 4 relatively short questions in
  that time period.
- All questions will be answered verbally, or by typing text or code into a Forum
  workbook. You will not be expected to use the whiteboard.

### Assignment submission

After the interview you will need to submit a pdf document containing
two paragraphs of your reflections on how the interview went, and any
points that you wish you had mentioned in the interview.

We strongly suggest that you complete and submit your reflection straight
after the interview while it is still fresh in your mind.

## Example questions

Below are a selection of questions similar to what will be asked in the
interview. This should help give you a feel for the types of questions
asked.

Please don’t look at the questions and freak out! Some of you will be stressed
out that you don’t know the particular syntax for doing X, and we want to
reassure you that we are probably rusty on the exact syntax as well!
When developing we would have a tab open to refer to specifics.
However we do believe that you should be able to speak knowledgeably about
the area of the problem, and just generally keep your wits about you under pressure.

### 1. HTML (easy)

What does the `<meta charset="UTF-8">` tag in HTML specify?
Where does it appear, and why is it necessary?

### 2. SQL (easy)

Write an SQL query to retrieve all columns from a table called `users` where the `age` is greater than 25.

### 3. SQL (intermediate)

Explain the ACID properties in database transactions and why they are important.
Give examples to strengthen your answer.

### 4. SQL (intermediate)

Explain database normalization, and why it's important.
Give an example of a schema that's not normalized, and how it might be
normalized.

### 5. Flask (intermediate)

The following Flask route is supposed to return JSON data but throws an error:

```python
@app.route('/data')
def data():
    return jsonify['status': 'success', 'data': []]
```

Identify and fix the issue.

### 6. Object orient programming (easy)

Define abstraction in object-oriented programming using an example in
Python. Why is abstraction important in Software Engineering?

### 7. Security (easy)

Review the following code snippet for security vulnerabilities and suggest improvements.

```python
username = request.args.get('username')
password = request.args.get('password')
query = "SELECT * FROM users WHERE username = '{}' AND password = '{}'".format(username, password)
result = db.execute(query)
```

### 8. SQLAlchemy debugging (intermediate)

 In SQLAlchemy, you receive an IntegrityError when trying to insert data.
 What could be the cause and how do you resolve it?

### 9. Object-oriented programming (difficult)

Given the code below, why does print(dog.age) raise an AttributeError? How can you fix it?

```python
Copy code
class Animal:
    def __init__(self, age):
        self.age = age

class Dog(Animal):
    def __init__(self, name):
        self.name = name

dog = Dog("Buddy")
print(dog.age)
```

### 10. SQL (difficult)

You have a SQL query that is not using an index on the email column due to a function applied in the WHERE clause.

```sql
SELECT * FROM users WHERE LOWER(email) = 'test@example.com';
```

Explain why the function might be necessary.
Explain why this query might not use the index and suggest a way to rewrite it to improve performance.

## Frequently asked questions

1. **Can I run given code?** In some cases, yes, and in some cases, no. It will be made clear to
  you if you can or not
2. **Am I allowed to use Google or another search engine?** Please don't. Talk to your professor 
  about your thoughts, and they will help guide where possible.
