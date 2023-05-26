That is how you see the program launch at the moment. The publisher is "Unknown", because certificate authorities does not respect the law especially EU GDPR, forcing me to refuse buying the certificate in favor of preserving my personal information:
![image](https://github.com/dragokas/hijackthis/assets/19956568/e2142580-f9d1-4fa4-91d3-ab2747d0ea34)

The walkaround is the following:
 - Open HiJackThis.exe file properties (RMB on file => Properties).

![image](https://github.com/dragokas/hijackthis/assets/19956568/d6a10a89-2dce-40c8-a03d-f94da83bf336)

 - Open "Digital signature" tab, select any of 2 signatures and press "Details" button

![image](https://github.com/dragokas/hijackthis/assets/19956568/5b460d4a-d042-4378-96ea-7d5eae0ee88f)

 - Press "View certificate" button

![image](https://github.com/dragokas/hijackthis/assets/19956568/4ffd93cf-9811-40c8-b3a7-76944c165280)

 - Press "Install certificate" button

![image](https://github.com/dragokas/hijackthis/assets/19956568/78c85d0b-fdcd-4af1-b0e6-df9e5a0aa65a)

 - Select "Local machine" and press "Next" button

![image](https://github.com/dragokas/hijackthis/assets/19956568/a2499079-7deb-405a-9441-4945ac8d3616)

 - Apply with "Yes" if UAC window is appeared
 - Select "Place all certificates in the following storage", then press "Browse..." button and select "Trusted root certificate authorities", then click "OK", "Next" and "Finish".

![image](https://github.com/dragokas/hijackthis/assets/19956568/430ac3de-379d-4abe-a948-97ea84ca5b5c)

 - Now you may close all windows.
 - When you run HiJackThis.exe, the following publisher and description should appear:

![image](https://github.com/dragokas/hijackthis/assets/19956568/48945d3a-3bbc-4d90-90c1-a3607516f7e1)

Also the digital signature verification should fully be passed:

![image](https://github.com/dragokas/hijackthis/assets/19956568/10908011-47cb-44aa-b5a9-8c652969669b)

> If you even want to remove this certificate for some reason, you may do it with Win + R, and run "certmgr.msc" snap-in