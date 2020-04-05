## Apply Redis Security

* Step1: `config set requiredpass welcome`  
* Step2: `set mykey value1`  
* Step3: You will receive a error `(error) NOAUTH Authentication required`  
* Step4: `auth welcome`
* Step5: `set mykey value`

In this way, we can access authentication.