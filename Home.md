Welcome to the Hosting-a-Static-Site-in-AWS-S3 wiki!

<h1><a href="https://app.tango.us/app/workflow/7b08a60f-a4e1-4f92-8269-c31a13acf88d?utm_source=magicCopy&utm_medium=magicCopy&utm_campaign=workflow%20export%20links" target='_blank'>[How To Configure S3 Static Website in AWS]
</a></h1>

<div><b>Creation Date:</b> October 2, 2023</div>
<div><b>Created By:</b> Ranjit Khadka</div>
<div><a href="https://app.tango.us/app/workflow/7b08a60f-a4e1-4f92-8269-c31a13acf88d?utm_source=magicCopy&utm_medium=magicCopy&utm_campaign=workflow%20export%20links" target='_blank'>[View most recent version ](https://app.tango.us/app/workflow/7b08a60f-a4e1-4f92-8269-c31a13acf88d?utm_source=magicCopy&utm_medium=magicCopy&utm_campaign=workflow%20export%20links)</a></div>
<div style="height: 24px">&#8203;</div>
<hr />
<div style="height: 24px">&#8203;</div>


<div><h3>1.  Login to your AWS environment. Click on Services.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/4c02b463-0856-4971-8a7e-2fbf19b390ce/9f29fdfd-2688-420a-a68c-6e26c1dd81f4.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=50&mark-y=2&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz04OSZoPTM5JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt=" Login to your AWS environment. Click on Services." />
</div>

<div><h3>2. Click on S3</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/51660ded-1d5a-4b07-95b7-6cd6b296dc26/68d7ca41-6d0b-4693-8924-9d8c45bd4415.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=340&mark-y=128&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xNTQmaD00MiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on S3" />
</div>

<div><h3>3. Click on Create bucket.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/fd0a2260-a502-4342-b12b-0e6f3d58034b/36876967-3ed3-45e6-8c18-9bc37f9dc2e6.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=1008&mark-y=175&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMTYmaD0zMiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on Create bucket." />
</div>

<div><h3>4. Give it a name > select your region.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/a29ff4c1-dd20-4cd1-a63f-2c79922cc16d/f139322f-ef74-4701-b752-eb05a58a3974.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.2564&fp-y=0.3274&fp-z=1.4619&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=113&mark-y=347&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkNlZDI0NDcmdz02NzQmaD00NyZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Give it a name &gt; select your region." />
</div>

<div><h3>5. Click on Create bucket. 
Bucket Names requirement:
Must be unique across all of AWS.
Must be 3 to 63 characters in length.
Can only contain lowercase letters, numbers, and hyphens.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/0b047b42-77bf-4b9a-bf57-5ed357f9c1d6/f5f337a0-f36d-497b-b65d-02e6c5f3965b.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=596&mark-y=706&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMTYmaD0zMiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on Create bucket. 
Bucket Names requirement:
Must be unique across all of AWS.
Must be 3 to 63 characters in length.
Can only contain lowercase letters, numbers, and hyphens." />
</div>

<div><h3>6. Click on the bucket you just created.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/9aaee247-5e72-4e14-a1e2-6b9ac0e8bd52/db808e96-5634-4249-881c-cfbed68e6f73.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.1361&fp-y=0.4179&fp-z=2.6951&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=325&mark-y=359&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkNlZDI0NDcmdz0yMzAmaD01NiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on the bucket you just created." />
</div>

<div><h3>7. Click on upload and select your html file (index.html) as well as any .js or .css.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/7ace8d6f-b124-4797-934d-23e73f2c87af/1bb13069-1949-4091-85ed-d80ede7f6592.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=839&mark-y=269&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz05NiZoPTMyJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on upload and select your html file (index.html) as well as any .js or .css." />
</div>

<div><h3>8. Click on properties, scroll to the bottom of the page to enable Static website hosting. </h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/e871cfb1-a361-4b29-b543-89fc71330f84/df969b62-e1f1-47c4-9043-746e9bbbb3e6.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=135&mark-y=150&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz05NiZoPTUxJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on properties, scroll to the bottom of the page to enable Static website hosting. " />
</div>

<div><h3>9. Click on the edit button and then enable.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/a26fc85e-d297-4b20-8c6c-93232a27da67/99cbadaf-aaa3-475e-b6f7-81c9dddb67b3.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=1048&mark-y=483&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz02MiZoPTMyJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on the edit button and then enable." />
</div>

<div><h3>10. Click on save changes.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/c73fac74-2f8c-4ddf-a2c5-8d3b55c36501/9231e33f-a301-4540-876d-c32f4fe9c521.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=598&mark-y=706&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMTMmaD0zMiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on save changes." />
</div>

<div><h3>11. Click on properties.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/617e5781-fdf1-4993-a398-dd884859afcc/289d5e20-c58b-4c03-8447-ae7786975add.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=135&mark-y=150&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz05NiZoPTUxJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on properties." />
</div>

<div><h3>12. Click on permissions.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/70f4fdf7-38ac-4134-a440-b77412a369e5/7bfc6faf-3df0-42f7-8949-92f9fb94b24b.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=225&mark-y=150&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMDMmaD01MSZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on permissions." />
</div>

<div><h3>13. Click on edit.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/4bde21d0-d0ab-4278-b0ad-80beae175057/0deb99ac-ee95-4454-a2af-bf0a56e978d8.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=77&mark-y=447&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz02MiZoPTMxJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on edit." />
</div>

<div><h3>14. Click on save changes.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/3e5530e3-c7b3-4405-95c4-38109c18b044/2551bd23-b23d-40c7-a343-3fdabd5dc1da.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=598&mark-y=587&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMTMmaD0zMiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on save changes." />
</div>

<div><h3>15. Type "confirm" and click on confirm.</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/a48b0349-59dd-4d7c-8a9a-ef6ad43c78db/cfe13d8e-9ea0-448a-85b6-b29d0880a092.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5007&fp-y=0.5759&fp-z=1.4691&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=264&mark-y=364&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkNlZDI0NDcmdz02NzEmaD00NSZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Type &quot;confirm&quot; and click on confirm." />
</div>

<div><h3>16. Under Permissions, click on edit Bucket policy. Update the Resource with your bucket arn.</h3>
<p>{<br>"Version": "2012-10-17",<br>"Statement": [<br>{<br>"Sid": "AllowPublicAccesstoObjects",<br>"Effect": "Allow",<br>"Principal": "*",<br>"Action": "s3:GetObject",<br>"Resource": "arn:aws:s3:::yourbucketname/*"<br>}<br>]<br>}</p>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/760a2b4f-62b9-44c8-87cd-3c919210da01/a8de4c1c-54fb-4e8f-bdb0-6678224bfece.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.4588&fp-y=0.6850&fp-z=1.0688&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=83&mark-y=316&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkNlZDI0NDcmdz0xMDEyJmg9Mzk0JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Under Permissions, click on edit Bucket policy. Update the Resource with your bucket arn." />
</div>

<div><h3>17. Click on Save changes</h3>
<img src="https://images.tango.us/workflows/7b08a60f-a4e1-4f92-8269-c31a13acf88d/steps/22758aa4-6c5b-4312-ae7b-da6d97498ffc/10a67b66-ab8f-43f3-8dd7-8ecea920cc54.png?fm=png&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&mark-x=1012&mark-y=706&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTMlMkNlZDI0NDcmdz0xMTMmaD0zMiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" style="border-radius: 8px; border: 1px solid #F4F2F7;" width="600" alt="Click on Save changes" />
</div>
