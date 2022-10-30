# 대칭 암호화 (Symmetric Encryption) 
### 개요 (Introduction)
* 대칭 암호화라는 이름은 동일한 키를 사용하여 데이터를 암호화하고 해독해야 하는 데서 유래합니다. <br>
* 데이터가 데이터베이스로 전송될 때 암호화 키를 설정하고 동일한 키를 사용하여 데이터를 해독할 수 있습니다. <br>
* 데이터의 무결성과 기밀성을 유지해야 하므로 데이터를 암호화하고 인증하는 데 사용되는 두 세트의 키를 저장합니다. <br>
 
### 목적 (Purpose)
* 데이터베이스 객체를 암호화하는 데 사용, 기밀성을 보장 (Confidentiality)
* 데이터베이스에서 객체를 불러올때 정보의 진실성을 보장 (Integrity)

### 암호화 알고리즘 (Encryption Algorithms)
<table>
<tr>
<td>알고리즘 이름</td>
<td>기능</td>
</tr>
<tr>
<td>AES-CBC</td>
<td>Random한 초기화 벡터(IV)와 비밀 키를 받습니다.<br> 키값과 IV를 시작으로 128비트 블록단위로 문서를 암호화합니다.<br>문서를 암호화하여 기밀성을 보장합니다.</td>
</tr>
<tr>
<td>HMAC</td>
<td>키와 암호문을 이용하여 HMAC는 수신자가 메시지의 무결성을 보장할 수 있는 해시를 리턴합니다.<br>해시값을 재확인하여 무결성을 보장합니다.</td>
</tr>
</table>

### 암호화 알고리즘 (Flowchart)

![](https://i.ibb.co/L65dBSG/symmetric-1.png)



* 암호화 키값, HMAC 키값 Key-Store에 저장




# 비대칭 암호화 (Asymmetric Encryption)



# 국군 야전 상황보고체계의 End-to-End Encryption 체계