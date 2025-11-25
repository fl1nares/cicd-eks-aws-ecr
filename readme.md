### Demo Project 7
### Complete CI/CD Pipeline with EKS and AWS ECR

<p></p>
<img src="images/11.png" width="70%" />
<p></p> 

<img src="images/7.png"  height="50"/>

**Technologies used:** Kubernetes, Jenkins, AWS EKS, AWS ECR, Java, Maven, Linux, Docker, Git

**Project Description:**

<details><summary>Create ECR Repository</summary>

![img.png](images/img.png)

</details>
<details><summary>Create Credential for ECR repository in Jenkins</summary>

![img_2.png](images/img_2.png)

    aws ecr get-login-password --region eu-south-2

Copy the password into the jenkins ecr-credentials AWS user 

![img_1.png](images/img_1.png)

</details>
<details><summary>Create Secret for AWS ECR Registry in EKS cluster and adjusted
reference in Deployment file</summary>

    kubectl create secret docker-registry aws-registry-key --docker-server=009537862232.dkr.ecr.eu-south-2.amazonaws.com --docker-username=AWS --docker-password=eyJwYXlsb2FkIjoibHUyWUN6SDhZZlQvNElyR0c2K0lBWFc5ZjVGRHVUaHRUTE1DZWN1S2JtZXNXVlpaQjdhNy8rSHlSUU4vZDAwVGtZajhWTFdXWUpydUFCb0RueGg5SE83SmlvalVnUU9qYmlpUHVZWFg5YnpEU1I2UGoxZEdpS20rek1aMXQra29jeFdQbjB0eGtFMUE3NWRwcHRRcWc5dXl6ak1xblNQRXRJKzVtd3BIa0c1KzNCbktMWU1JWVlpcFpaVldleWdTTWE5WDJNRHptUElEVjlLU2RPSk05dFBOMWlwcE1WSVMwUXBZRGt6MjdVQ1dNaElpcDJhTmhlV0lnSFJPeWFaOXI1Z2prUk9OY2lDdnM3VGZzaTFnNlJlZ0FSS1p5OGEwc0JVR2JBNExNeWc2dnNKUElocFZDeW91Y1FMNmUxVXVzUTlBM1laZHlCNDJlcGxKVURIZXZRR0F4enYxYTFRVHpnMG9teGxsV0JkMDVpL2pZYkdqNVFvWmhYMXJsTGJ6YjM5VDJtT2JVaTJ5TXRuNWFYbzNmejBRRUg4WlpHTnR5QTFCRC93aWUxZEdoV3VUWm9HVSs5VERHZSt3YkZLck1sWVlpWU1XY09PcEw5UXplQWxRVm1LaXVDTHZvaHVkdzZWNDlDLzhpU01uM00yK0JWOXlITjIwRXZtOGRUTmdzTkd3ZGg3UFlseUNiSTdkNENoK05XdHh2NU1pcjAxNUg1Qk84Ums0UUNiKzYvN2EydFBmdEZsNDhQNFBhc0dmcFk4SU9INVRobFFCVy9STmpCa3JNeUJWSUZaelRNenBBb01QcG5GaytMV3YwcHhoRzBMWjc1M24raTZSQkNSdFRqYTBhREdGMGkyWS9SZVNIcEdTOVdJaEdTVy80MWxybWZVYnVnelA0QkYrL0pQZ21xNzYxU0VicTRzcVdLU3N1Q3k4Vko2TkdIWWpTOUx4TTQxbHVzekwvaXNGN1N6RXErUFN2RXVZRXhvTmFKRFdWTHIvdHlUUFJIZEZyTXoyQXZ5U2QrMDFRakpONDNSVk93UkNyTEFpaGZRUDFEZ290TzNROHMyK1UwOFIwVmgrZlB6VkJuK05IWHNYRW1DN3p6LzIwQmtXRmRxNEZzdDN4YTVsNUozcU1JVjM1aUJGM1oxUTZrbU83SDQ4alpSajF0MEZubS80eWxUNm5YMUhJT01PeTd1ZmlneERSK3Q3SkMyRDZFQW9TZUlZL0h3VjgvWTVRQXF6YzJGRFZFS2FKbGNtQk5EV3ZtbjFGaStPNmdxNTQ0THA4V00zVGg4U1hOdjkwckEvcGVMMHVPRFI4TGVCVE9PdHpxRmw2NUFYRk1vdVhycS9YNlFtTGdNanRHY3hBSlJRMnA4ZWRXbitxWUVNaWxCQ0NvVW5QRXNWMTQyR3pJK2ZyQWRteW9VM1ZFL2tkdmMrSGwxU3JnQmVZWVhmdkRDVVVyL1YrcFFYV1l0MElEUEljUHZuTnk3ZVFUYVZIb0trZVgvbGcrbmxxczV6Z3ZLQmpVaEZIZUM2U1dMR1NnVGJ5TUNadW9zOGd3T2c3SG96c00wYjVGZGk4MVpDMUlXeUdoOVQ2UytyNGI1Uk03eU5vR2VJbzFpdy9vajdqUlIvSzJsdlQrbHRSOVlNeUZ3Z2J2T0wvbTgrdDFod3RqdVJVSFdDUmZ4aGRpS3NaZE9RYlZISmVoRXBKWlpDSGJCcHZhSms5TDEveFhjcGhUdkJxUWcrdXhSWEoyYVlkQ05LTnd2NStYUWhtWnV6cVdmb25SOEo3MEtNL2NFRzRuSVcyK1dOMzBOblVGUHNXelhEVEt2REp1OW9BWjN4YnJFbGNYRWRjbzAzeFQ2dFRzRTNCelVucS8zYmU3SjUrd1NyZE5XMnJPV1hRZ05RbjZOeXZRRHpjOE1QODI2ZXVqVkFNTjJYOXJzdWxuMlRCZVd6eUxWTkNwWXcyUytaOVlpaHpGOXNEdEc2L0hQcERhbzAyb2g1aWdQK2VlVnVtNTVpTkh0Yk9QVmQwT1dpR01KK210ZTRoa3NocWdRd2t4TXBDVTlHZ2djY1EzdUdSVEU9IiwiZGF0YWtleSI6IkFRSUJBSGpnQ2t3b3FJWk9nVUdjNjhVVEZqZlhGK2FSL1Q2eEJUdGJmdElPaTU4U3J3SHVLK0pDaEo3Y1dhOUdWdXdHcGxjMkFBQUFmakI4QmdrcWhraUc5dzBCQndhZ2J6QnRBZ0VBTUdnR0NTcUdTSWIzRFFFSEFUQWVCZ2xnaGtnQlpRTUVBUzR3RVFRTTgrTFExUHZsOVZsdG1lZDhBZ0VRZ0R0alYrM2hJc2ptTGNGcWUxMW5EU1BGc2hxV0NCNnk2RDRFa0pYRE9DNXR6U2E2OFhHTGVwRDFCb095UTZrOTRtRlh0Q3ZHSmFud2pzdFc2dz09IiwidmVyc2lvbiI6IjIiLCJ0eXBlIjoiREFUQV9LRVkiLCJleHBpcmF0aW9uIjoxNzYxMTI5NTAwfQ==
    secret/aws-registry-key created

</details>
<details><summary>Update Jenkinsfile</summary>

    see Jenkinsfile

</details>
<details><summary>Execute Jenkins Pipeline</summary>

![img_4.png](images/img_4.png)

![img_3.png](images/img_3.png)

    kubectl get pod
    NAME                              READY   STATUS    RESTARTS   AGE
    java-maven-app-6c564cdcbc-22jzr   1/1     Running   0          4m15s
    java-maven-app-6c564cdcbc-f6pbv   1/1     Running   0          4m15s

</details>


