**BASIC QUERIES**
1)
create table student(
  id int primary key,
  name varchar(30),
  gpa decimal(3,2));

![Screenshot 2024-11-03 135251](https://github.com/user-attachments/assets/8a42aae5-f56b-494a-b132-a35172a56eae)

2)
ALTER table student add department varchar(10);

![Screenshot 2024-11-03 140506](https://github.com/user-attachments/assets/c44ec5d9-d459-4abf-b963-962edcb331d0)

3)
 ALTER table student drop department;

![Screenshot 2024-11-03 140657](https://github.com/user-attachments/assets/b823d8fe-2420-439f-81b7-481997bc584c)

4)
 insert into student values(1,"Riya",8.5);
 insert into student values(2,"Menaga",8.9);
 insert into student values(3,"Sneka",7.5);

![Screenshot 2024-11-03 141203](https://github.com/user-attachments/assets/0dcb4608-4311-4e9d-a7bd-268a11accc35)
 
5)
insert into student values(4,"Mathi",9.0),(5,"Preethi",7.1),(6,"Meera",8.2);

![Screenshot 2024-11-03 141654](https://github.com/user-attachments/assets/6224d1be-bab4-45cb-9a74-cd2c94f61214)

6)
insert into student(id,name) values(7,"Shree");

![Screenshot 2024-11-03 142150](https://github.com/user-attachments/assets/773b06ab-3c3d-4ef4-b93d-5093e45c7ca6)

7)
select *from student;
![Screenshot 2024-11-03 142504](https://github.com/user-attachments/assets/e220b57e-9802-41f8-8850-f5565bef52ce)

select id,name from student;


**WHERE CLAUSE AND CONDITIONS**

8)
create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Priya','Teacher',55000);
insert into employee values(2,'Deva','Engineer',80000);
insert into employee values(3,'Mathi','HR',90000);
insert into employee values(4,'Pooja','CEO',95000);
insert into employee values(5,'Preethi','Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Sneha','HR',85000);
insert into employee values(8,'Rithani','Professor',92000);
insert into employee values(9,'Shree','Manager',57000);
insert into employee values(10,'Swetha','CEO',95000);

![Screenshot 2024-11-03 151929](https://github.com/user-attachments/assets/47c068f3-7bf2-4bd7-9c6c-d9dcf6f68ed4)

9)
select * from employee
where ename="Dharshini";

![Screenshot 2024-11-03 152344](https://github.com/user-attachments/assets/0074e448-b452-4ba7-8947-020ee0a0c7b3)

10)
select * from employee
where ename<>"Dharshini";

![Screenshot 2024-11-03 153435](https://github.com/user-attachments/assets/44c9ad75-673b-4bed-a221-208afcaa111a)

11)
select emp_id,ename from employee
where ename<>"Dharshini";

![Screenshot 2024-11-03 153636](https://github.com/user-attachments/assets/c78d4f6c-bccf-4c73-8632-d52e0c7ff107)

12)
select * from employee
where salary>80000;

![Screenshot 2024-11-03 153813](https://github.com/user-attachments/assets/1d8567ef-faf6-4ea4-9ae9-51b40eab8b6b)

13)
select * from employee
where salary<60000 and job="Manager";

![Screenshot 2024-11-03 154009](https://github.com/user-attachments/assets/d44e8ccc-dd4a-48cd-bd35-edc858164ed2)

14)
select * from employee
where job="Manager"or job="HR";

![Screenshot 2024-11-03 154943](https://github.com/user-attachments/assets/4f9623a9-984a-4550-85cb-015695fe8e63)

15)
select * from employee
where job in ("HR","CEO");

![Screenshot 2024-11-03 155228](https://github.com/user-attachments/assets/3265cf81-7a4f-488f-95d3-a84067867d94)

16)
select * from employee
where job NOT IN ("CEO","Manager");

![Screenshot 2024-11-03 155555](https://github.com/user-attachments/assets/3a50b6a5-fc09-4018-bf24-920b666598e8)

17)
select * from employee
where salary between 60000 and 90000;

![Screenshot 2024-11-03 155746](https://github.com/user-attachments/assets/8f0099b9-e09b-4865-9edb-5fce15ac0fad)

18)
select * from employee
limit 5;

![Screenshot 2024-11-03 155856](https://github.com/user-attachments/assets/cc34a80d-a417-4429-a8a1-b919add49be6)

19)
select * from employee
where ename like 'D%';

![Screenshot 2024-11-03 160135](https://github.com/user-attachments/assets/5608662f-4a29-4f2b-a245-819b9cea7fa4)

20)
select * from employee
where ename not like 'D%';

![Screenshot 2024-11-03 160259](https://github.com/user-attachments/assets/6ce6044b-ec6d-4a6c-bd1b-ec00ab6d6996)

21)
select * from employee
where ename  like 'S%A';

![Screenshot 2024-11-03 160414](https://github.com/user-attachments/assets/06a74cbd-60ba-49b0-9920-ddb442024932)

22)
select * from employee
where ename  like '%i%';

![Screenshot 2024-11-03 160629](https://github.com/user-attachments/assets/7d6bdef0-a4c0-42fe-90db-bbd8fb7f81fa)

23)
select * from employee
where ename  like '__i%';

![Screenshot 2024-11-03 160807](https://github.com/user-attachments/assets/9381efa7-9f42-4bb7-8e69-842bca2f8597)

24)
update employee set job="scientist";

![Screenshot 2024-11-03 161114](https://github.com/user-attachments/assets/4330b6be-c8e2-4680-9bba-547efb7b6683)

25)
update employee set job="Scientist" where job="Dentist";

![Screenshot 2024-11-03 161648](https://github.com/user-attachments/assets/a00867c1-7b03-4fee-a644-d820522394c9)

26)
delete from employee where emp_id=10;

![Screenshot 2024-11-03 161844](https://github.com/user-attachments/assets/54c4f8c5-6b15-4075-8d30-35837e301310)


**Distinct and Order by**

27)
select distinct job from employee;

![Screenshot 2024-11-03 162201](https://github.com/user-attachments/assets/865c5e2d-2794-4ada-91a3-70bf99cdc767)

28)
select * from employee
order by ename;

![Screenshot 2024-11-03 162448](https://github.com/user-attachments/assets/6a920e8b-549c-4c6c-8dba-00f267495fbf)

29)
select * from employee
order by salary desc;

![Screenshot 2024-11-03 162608](https://github.com/user-attachments/assets/0bf7c8a9-d770-495b-b14c-a6ea3f9b72a6)

30)
select * from employee
order by salary ,job;

![Screenshot 2024-11-03 162842](https://github.com/user-attachments/assets/058e9ca4-57ee-4c3b-b2e7-f3407209bab6)

31)
select * from employee
where job="Manager"
order by salary;

![Screenshot 2024-11-03 163055](https://github.com/user-attachments/assets/45fbd143-1836-4a95-96c6-e119e4674b9d)

32)
select * from employee
order by job;

![Screenshot 2024-11-03 163251](https://github.com/user-attachments/assets/196f58b0-335e-4c38-a13a-30cb6c029034)

33)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);

![Screenshot 2024-11-03 164026](https://github.com/user-attachments/assets/dbee94af-d12c-4b3d-99eb-f19b62880d0f)

34)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;

![Screenshot 2024-11-03 164222](https://github.com/user-attachments/assets/26b86030-fb26-4385-ae84-5333f32e1337)

**FUNCTIONS IN SQL**
**Aggregate functions**

35)
select count(*) from employee;

![Screenshot 2024-11-03 164602](https://github.com/user-attachments/assets/d4ee7ed2-dcde-4a41-871a-71b107a89932)

36)
select count(*)total_employees from employee;

![Screenshot 2024-11-03 164714](https://github.com/user-attachments/assets/237de20f-fc81-4cd4-abf1-99fe697b4d1d)

37)
select COUNT(*)TOTAL_HR from employee
where job="HR";

![Screenshot 2024-11-03 164935](https://github.com/user-attachments/assets/bd07a024-47bf-4c3c-8336-bb6be2f19258)

38)
select avg(salary) from employee 
where job="HR";

![Screenshot 2024-11-03 165116](https://github.com/user-attachments/assets/7818170b-5ee8-4440-a691-d908085d18f8)

39)
select sum(salary) from employee 
where job="Manager";

![Screenshot 2024-11-03 165229](https://github.com/user-attachments/assets/478cd574-a13e-433d-b2ae-9baf0427eeed)

40)
select max(salary) from employee;

![Screenshot 2024-11-03 165343](https://github.com/user-attachments/assets/f298b36d-4906-4e73-bbd8-fdd11aac2c58)

41)
select min(salary) from employee;
![Screenshot 2024-11-03 165421](https://github.com/user-attachments/assets/3a982ae1-39a3-4c71-962b-8442493f9adc)

**String functions**

42)
select ename,format(salary,0) salary from employee;

![Screenshot 2024-11-03 170525](https://github.com/user-attachments/assets/f6c6bd99-3787-420f-b2a9-5851ef51b2ca)

43)
select ucase(ename) name,salary from employee;

44)
select ename,char_length(ename) char_count from employee;

45)
select ename,concat("Rs",salary) from employee;

46)
select ename,left(job,3) from employee;

**DATE AND Date functions in sql**

47)
alter table employee add column hire_date date;

![Screenshot 2024-11-03 171636](https://github.com/user-attachments/assets/d97c27b9-cc1e-4dff-83bc-d557eaabcb58)

48)
update employee set hire_date="2005-08-18";

![Screenshot 2024-11-03 171835](https://github.com/user-attachments/assets/19811db9-3c76-47d8-add7-fd0abe62520f)

49)
update employee set hire_date="2017-01-11"
where job="Manager";

![Screenshot 2024-11-03 172342](https://github.com/user-attachments/assets/02d190a9-8edc-41e7-8c22-1e257996b4f7)

50)
select now();
to display current time

51)
select date();

![Screenshot 2024-11-03 172708](https://github.com/user-attachments/assets/41484317-3eea-48cb-92b1-0327349cf3e8)

52)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year

53)
select datediff(curdate(),"2017-01-11");

54)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";

**GROUP BY AND HAVING**

55)
select job,avg(salary) from employee group by job;

![Screenshot 2024-11-03 174401](https://github.com/user-attachments/assets/7cb38d0b-1c27-4c87-9857-5104b6dc9e38)

56)
select job,count(emp_id) from employee group by job;

![Screenshot 2024-11-03 174541](https://github.com/user-attachments/assets/14631be1-69e2-407f-99b4-3a8ef9b09b83)

57)
select job,salary from employee group by job;

![Screenshot 2024-11-03 174926](https://github.com/user-attachments/assets/aeb61768-bd38-4d3a-8fe7-488693f2b2e4)

58)
select job,ename from employee group by job;

![Screenshot 2024-11-03 175009](https://github.com/user-attachments/assets/4ed2c874-14ae-48b8-9a8f-13227b3ec01f)

59)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;

![Screenshot 2024-11-03 175219](https://github.com/user-attachments/assets/bf304956-a93e-4e6c-9dcf-f6cad102f05f)

60)
select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job;

![Screenshot 2024-11-03 175425](https://github.com/user-attachments/assets/9df59e77-d67a-4bb6-b68b-a3202aa572cc)

61)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;

![Screenshot 2024-11-03 180223](https://github.com/user-attachments/assets/f26d8f59-eba3-4a80-82f9-a53cbfe23f09)

**Constraints**

62)
create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);

![Screenshot 2024-11-03 181427](https://github.com/user-attachments/assets/3c7a952b-6be8-4623-b7b6-e5256e3dd762)

63)
alter table employee
modify ename varchar(30) not null;

64)
alter table employee
alter job set default 'unassigned';

65)
alter table employee
alter job drop default;

66)
alter table employee
add constraint check_salary check (salary>50000);

**FOREIGN KEY**
67)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');

![Screenshot 2024-11-03 191600](https://github.com/user-attachments/assets/f54693ce-f4ff-45d3-8ea8-437e1e970e8f)

68)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Priya','Teacher',55000,2);
insert into employee values(2,'Deva','Engineer',80000,3);
insert into employee values(3,'Mathi','HR',90000,1);
insert into employee values(4,'Pooja','CEO',95000,2);
insert into employee values(5,'Preethi','Manager',58000,3);
insert into employee values(6,'Dharshini','Dentist',60000,1);
insert into employee values(7,'Sneha','HR',85000,2);
insert into employee values(8,'Rithani','Professor',92000,3);
insert into employee values(9,'Shree','Manager',57000,2);
insert into employee values(10,'Swetha','CEO',95000,3);

![Screenshot 2024-11-03 191705](https://github.com/user-attachments/assets/2b69520d-5138-46c8-ad88-7eb6a0136a44)

**INDEX**

69)
create index name_index on employee(ename);
creating index

70)
alter table 
drop index name_index;

**ON DELETE**

71)
delete from Branch where branch_id=2;

![Screenshot 2024-11-03 195038](https://github.com/user-attachments/assets/cfc9f130-7fc8-4808-9ad4-4607dfdde47e)


![Screenshot 2024-11-03 195110](https://github.com/user-attachments/assets/9e086bc1-0705-4adc-890e-ee3816a3bfb2)


**JOINS**
72)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;

![Screenshot 2024-11-03 200321](https://github.com/user-attachments/assets/8672296f-76e3-41a3-a5e3-0e3808f141a8)

73)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

![Screenshot 2024-11-03 200918](https://github.com/user-attachments/assets/5862bd82-0d9a-4ed3-a688-87a8ffa0067e)

74)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

![Screenshot 2024-11-03 201222](https://github.com/user-attachments/assets/826d3ab9-0e34-4346-b0ac-db7e8a268c27)

75)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

![Screenshot 2024-11-03 201638](https://github.com/user-attachments/assets/8e0dd422-6a82-49f9-8b75-019337719d9e)

76)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;

![Screenshot 2024-11-03 202026](https://github.com/user-attachments/assets/17f597e7-e45b-451c-b2e9-7a9597816560)


**SubQueries,exists,Any,All**

77)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');

![Screenshot 2024-11-03 203644](https://github.com/user-attachments/assets/d0058385-4ab9-459a-ab5b-d8ee094b76a4)

78)
select * from employee
where salary=(select min(salary) from employee);

![Screenshot 2024-11-03 203825](https://github.com/user-attachments/assets/7debd07e-09c7-4d27-9964-1de40794997e)

79)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);


![Screenshot 2024-11-03 204455](https://github.com/user-attachments/assets/f8a0fd5c-5d4f-4850-aa41-4861f55af703)

80)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);

81)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");

**VIEWS**

82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;

![Screenshot 2024-11-03 205731](https://github.com/user-attachments/assets/b6cd46d6-ea1b-4712-a67e-f716d2038338)

83)
select * from emp_br
where job ="Manager";

![Screenshot 2024-11-03 205838](https://github.com/user-attachments/assets/8ab1807a-d995-4fbf-ad90-404c3c2e06d5)


84)
drop view emp_br;
































