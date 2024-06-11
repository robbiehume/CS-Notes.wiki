## Specific scenarios
* **Trim / replace a string** ([link](https://stackoverflow.com/questions/14816571/powershell-remove-or-replace-quote-marks-from-variable))
* **Join array object to string** ([link](https://stackoverflow.com/questions/7723584/powershell-how-do-i-convert-an-array-object-to-a-string-in-powershell))
* **Split array** ([link](https://stackoverflow.com/questions/37480885/powershell-split-keeping-only-the-2-first-part-of-string)): 
* **Extract substring** ([link](https://stackoverflow.com/questions/2988880/extract-a-substring-using-powershell))
* **Get current username** ([link](https://stackoverflow.com/questions/2085744/how-do-i-get-the-current-username-in-windows-powershell)): `$Env:UserName`
* Example using trim, split, join, and substring
    ```powershell
    $service = (npm pkg get name).Trim('"')  # dispatcher
    $full_version = (npm pkg get version).Trim('"')  # 2.0.0
    $version = $full_version.Split(".")[0,1] -join '.'  # 2.0
    $dev_user = $Env:UserName  # dev_robbie
    $user = $dev_user.Substring(4) # robbie
    npm run build
    aws s3 sync dist s3://$service-s3_bucket/$version/dist/ --delete
    ```
