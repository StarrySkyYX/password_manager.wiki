### 網頁:
> 1. index.html: 網頁初始
> 2. login.html: 使用者登入 (user_mail, password, botton_login)
> 3. register.html: 使用者註冊 (user_mail, password, confirm_password, botton_register)
> 4. home.html: 預覽所有已儲存帳號密碼(botton_add, botton_edit, botton_delete)
> 5. edit.html: 編輯/刪除已儲存帳號密碼(keyword, account_id, account_password, botton_edit, botton_delete)
> 6. add.html: 新增帳號密碼(keyword, account_id, account_password, botton_add)  
>> 使用變數:  
>> user_mail: 帳戶名稱  
>> password: 密碼  
>> confirm_password: 確認密碼  
>> keyword: 儲存帳戶之名稱  
>> account_id: 儲存帳戶之帳號  
>> account_password: 儲存帳戶之密碼  

### 文字檔:
> 1. users.csv: 儲存使用者資訊(已註冊帳戶)  
編號|姓名|帳號(email)|密碼
> 2. personal_accounts.csv: 儲存個別使用者保存的帳密  
帳戶名稱|帳號|密碼  

### 後端
> 1. user.py:  
類別: user (寫檔list)  
變數: email(String), password(String) >>> 使用者登錄用  
　　　accounts(dict) >>> Key:keyword(String)帳戶名稱；Value:account_id(String)帳號、account_password(String)密碼 >>> 使用者保存的帳戶  
　　　user_num(list)  
一般函式:  
　　def add(): 編輯  
　　def edit(): 修改  
　　def delete(): 刪除  
　　def write_info(): 寫入.csv  
　　def read_info(): 讀取.csv  
類別函式:  
　　def login(帳號, 密碼):回傳使用者資訊  
　　def read_users():回傳dict  
　　def register(帳號, 密碼):回傳boolean  
> 2. app.py:  
　　def botton_login():連結登入按鈕  
　　def botton_register():連結註冊按鈕   
　　def botton_add():連結新增按鈕  
　　def botton_edit():連結編輯按鈕  
　　def botton_delete():連結刪除按鈕  