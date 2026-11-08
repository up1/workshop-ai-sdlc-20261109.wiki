# Workshop
```
user intent => create intent.md => create spec.md 
```


## 1. Clarify requirement
```
/clarify-req  clarify req from @file:req01.md 

and try to create intent.md in folder ./outputs/login/ with use template @intent.md
```

## 2. Intent to spec
```
/to-spec generate spec from intent @outpits/login/intent.md
```

## 3. Develop
```
/web-developer
```

## 4. Review code
```
/review-code in folder @demo-web01
```

## 5. UI testing with Robotframework + SeleniumLibrary
Install and Config
```
pip install robotframework
pip install robotframework-seleniumlibrary

robot --version

pip list


```

Run
```
/ui-test-with-robot create test case in folder @demo-web01
```
