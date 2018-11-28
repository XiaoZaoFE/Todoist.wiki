### 修改AppDelegate.m

### xcode 登录自己的开发者
TARGETS General Signing 选择自己账户

```
#if DEBUG
  // 原来的jsCodeLocation保留在这里
  jsCodeLocation = [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index" fallbackResource:nil];
#else
  jsCodeLocation = [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];
#endif
```
### 选择运行模式 Generic iOS Device 或者 链接真机选择自己真机

### Product 点击 Archive 等待
Organizer 窗口打开

