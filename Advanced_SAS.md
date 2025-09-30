Welcome to the GouriShankarS.github.io wiki!
# SAS Advanced Examples 
![image](https://github.com/user-attachments/assets/a91b9ab7-227a-45dc-b603-5b58c75a842d)

<img width="2556" height="1179" alt="image" src="https://github.com/user-attachments/assets/1d49a404-1481-475c-904e-db2d286d9208" />

![image](https://github.com/user-attachments/assets/a0aa8408-b84a-49e5-a96a-6af881b85326)

![image](https://github.com/user-attachments/assets/a1b8fe14-a755-449e-8358-5e4216274df8)

![image](https://github.com/user-attachments/assets/0c543c9d-f506-4a3e-9d1b-fa9c7c5d5fb4)

![image](https://github.com/user-attachments/assets/6571bce0-a78f-4cdd-a2fc-75ad2169aa9e)

![image](https://github.com/user-attachments/assets/5a30925c-f84f-44c0-ba5c-e243d1f14ef8)

![image](https://github.com/user-attachments/assets/12f8fb3d-f72a-4897-a93d-685dca5d5e1f)

![image](https://github.com/user-attachments/assets/9ca24c60-48eb-4c49-a30b-cc8c04796d5e)

#### 2. Macro Parameters

Suppose you are asked to write a macro that returns mean value of a variable. The analysis variable, input and output data sets are dynamic.

%macro test (input =, ivar=, output=);
proc means data = &input noprint;
var &ivar;
output out = &output mean= ;
run;
%mend;
In the above code, test is a macro; input, ivar and output are local macro variables.

How to call a SAS macro -
%test(input=sashelp.heart, ivar= height, output=test);

#### Macros 
proc means data = sashelp.heart noprint;
var height;
output out = test mean= avg_height;
run;

proc sql noprint;
select avg_height into :var1
from test;
quit;
%put &var1; 
![image](https://github.com/user-attachments/assets/610ebc29-99cc-454b-a59e-862d63dcd4ce)

![image](https://github.com/user-attachments/assets/36f718dc-332d-4540-87eb-311487fe8ea2)
![image](https://github.com/user-attachments/assets/624c1e36-a838-4a6a-9cec-a73b88f60593)

![image](https://github.com/user-attachments/assets/66180bdd-e071-401a-9b68-cb092a11dc6f)

![image](https://github.com/user-attachments/assets/3549845d-07d5-4c92-80a5-8f00dea00e02)

![image](https://github.com/user-attachments/assets/b43792da-85f3-4db5-9853-2c13f3e8d056)

![image](https://github.com/user-attachments/assets/f391a457-6d2f-4ccf-a719-aa12e4f53637)

![image](https://github.com/user-attachments/assets/97bcd8ad-cf4d-45ae-93ae-039358b34cf9)

![image](https://github.com/user-attachments/assets/a1d48343-50cb-4f06-8603-acee305bd0ec)

