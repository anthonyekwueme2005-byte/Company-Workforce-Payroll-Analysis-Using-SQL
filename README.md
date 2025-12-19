# Company Workforce Payroll Analysis Using SQL
# Business Problem
A mid-size company in need of answers to important questions.
# Tool Used
(SQL)
# Key Questions Answered
1. Which departments are most expensive to run?
2. Are there salary inequalities within departments?
3. What department has the highest payroll?
# Insights
1. Finance has the highest payroll.
2. Salary disparities does not exist within any department.
3. Sales has the highest headcount.
# Sample Queries
SELECT
department, count(*) as employee_count
from employees
group by department
order by department desc;

SELECT
e.department,
count(*) as headcount,
avg(s.amount) as avg_salary,
sum(s.amount) as total_payroll
from employees e
join salaries s on e.employee_id = s.employee_id
group by e.department;
