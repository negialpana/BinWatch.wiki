Parse.com Login - BinWatch.ReapBenefit@gmail.com / BinWatch Password
Parse is supported on iOS 7 and above

Followed this link for setting up - https://www.parse.com/tutorials/ios-push-notifications. Make sure you have a iOS developer certificate created before starting.

Configuring a Push Enabled iOS Application

Make sure the bundle ID is correct
Code Sign(project + target) using development certificate
Adding Code for a Push Enabled iOS Application
```sh
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  ...
  UIUserNotificationType userNotificationTypes = (UIUserNotificationTypeAlert |
                                                  UIUserNotificationTypeBadge |
                                                  UIUserNotificationTypeSound);
  UIUserNotificationSettings *settings = [UIUserNotificationSettings settingsForTypes:userNotificationTypes
                                                                           categories:nil];
  [application registerUserNotificationSettings:settings];
  [application registerForRemoteNotifications];
  ...
}
```



