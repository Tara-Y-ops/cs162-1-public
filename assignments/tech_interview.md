# CS162 Tech Interview

In Week 15, we will schedule tech interviews with all students.
Each tech interview is in person, one-on-one with your professor.
The interview is 30 minutes in duration, however, some of that time is
allocated for an initial getting ready / setup period, and
a short post-interview period where comments and grades are recorded.
This means the interview itself contains about 20 minutes of content.

One way to think about this interview is that you are coming to
answer 4 prep assessment polls in person.
The purpose of the interview is to help you integrate the course content into a coherent whole.
You should review everything from CS162 and be ready to answer questions on any topic from the course.

During the interview **no AI tools are allowed**. Please **don't search the Internet**
while trying to solve a problem. Instead, talk to your professor, and let
them know what you are thinking. Where possible we will lightly guide you to
an answer, e.g., "Hmm, no I don't think that this is an issue with the imports
or with a version dependency, but maybe it has something to do with syntax."

## Grading

Each question should take about 5 minutes to answer.
Interviewers will give help as needed to help you answer 4 questions in the 20 minutes of interview time.
Your scores will depend on the depth of your answers and the amount of help you need.

### Scoring Rubric

You will get 1 score for each interview question.

* ⑤ Stupendous: After answering all 4 interview questions correctly within the available time, one of the questions from the _Really Tough Questions_ category was answered correctly, in detail, and with a clear explanation.
* ④ Excellent: The question was answered correctly, in detail, and with a clear explanation, including any follow-up questions asked by the interviewer.
* ③ On Target: The question was answered correctly, including any follow-up questions asked by the interviewer. To distinguish this score from a ④, one or more of the following was missing: correct answers but no or sparse explanation, or a follow-up question was answered incorrectly, or questions were answered correctly but required a hint/support from the interviewer.
* ② Revision Needed: The question was answered somewhat correctly. One or more parts of the follow-up questions were answered incorrectly, or explanations were mostly incorrect, or extensive hints/support were needed to get to the correct answers/explanations.
* ① Not Assessable: Despite support/hints from the interviewer, not enough information was provided in the answer to determine whether there is an understanding of the question/topic.

**Important note on clarifying questions:** You are encouraged to ask clarifying questions about the interview questions. Make sure the question is clear to you and then provide an answer. **Asking clarifying questions will not lead to any score penalty/reduction.** Getting hints about the answer to the question might.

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
