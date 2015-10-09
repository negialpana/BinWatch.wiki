Parse.com Login - BinWatch.ReapBenefit@gmail.com / BinWatch Password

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



