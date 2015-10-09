Crashlytics is a light weight crash reporting solution.  

**How To Integrate**  

- Created Account at https://fabric.io/ (Binwatch.ReapBenefit@gmail.com/ BinWatch's password).  
- On Login it allows to download an app which helps configure XCode Project for Crashlytics integration.  
- Just follow the app.  
- Login to https://www.fabric.io/login. It takes to Dashboard.  
- Enable Answers

**Logging**
* CLSLog(format, ...) - In Release builds, however, CLS_LOG silences all other output, resulting in logging that is about 10X faster than NSLog! (http://support.crashlytics.com/knowledgebase/articles/92519-how-do-i-use-logging).

* CLSNSLog(format, ...) - Passes through to NSLog so you can see the output in Xcode or on the device or simulator.