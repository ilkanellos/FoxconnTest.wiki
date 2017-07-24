# Installation Guide for Windows Server 2012 R2

## Getting the Web Server configurations ready

The general server roles and configurations were mentioned on the previous chapter. On this chapter the essential moves before the application's deployment will be discussed in order to set up the IIS server's environment correctly.

1. We run the Internet Information Services (IIS) Manager to get access to the web server's current state and configuration.

2. The first thing we want to do is to create a new "Application Pool" named ".NET Core" that does not have .Net CLR managed code.

![Setting up our application pool](https://lh3.googleusercontent.com/Lo-hQ6BUetWW28SLLd5Og1AiEpafrFw1ISA9GYT_-wPpro6DjH1l7Rs0lYftKrLgzyb8I6M-EjEqBxFA-RaHyUjZMPiFzXEa4TfT5J4HVL_9Wjq1nqCjh-ikSpotBZPPcy6S5fH7DD4QA83rBTxwVVhNEwg5DWBYZDtc34F2fEOjJNe60N6H53OBP23WXb4vG9NjO9B6iFmcAZ5f-FB1JfP_wtcdpSaTNAheIm33PmHsnoC7rsd3M4QB1q1OApQs_O_MchqMvpPBM53kI6hnknuHglc5cxiwiobyXAPmy57im02c_tSju_jmXxu4MGqdmyOXX1HAYzRWuttrri2yf1DvitZ_FkxSjKsdZ1T2mIt_hEGSLTG7ESx59FRfQIYkIXYUk27qPCfdIUPu7b4hgU-BSBBciW8EsoGAUTO1v1omP5b45I6Qut-PJ2IL00sDkpwv0Uk7l43-m-e54PIAgnzRxT2yTq86wxPPySN9ImfULKusVlI6pawPYtn5HjEMJqGwmZTzANG7Lq7y4vxFQORC7AefuSH2tbRCwTeomYgKlz7o3SALT24seVL8AMWiX-bMG3be9OECLyMDJxTIBlgBPl-PO4qHhBFvDAUz_0ZlFHdPker5a1jM=w1127-h901-no)

3. After our new application pool is configured, we go on to create a new empty web site on our server. We name it "FoxconnTest" and choose the newly created ".NET Core" as our application pool. After that we move on to configure the site's physical path, where our application will be published through Visual Studio and bind it to our server's IP address and desired port.

![Creating our new website](https://lh3.googleusercontent.com/T1G0lwoJiIDnIL5b5sRDOyuSZVEweRPpE_bzUBsIOH7k-n6c0qEJsmLvGzYqV8PblJwAx9crbxWW9p2CZTkI44uVRqQ1__PV0Yhz5MF2kzMkS6d9GffGAGpMpgBtcsOdqa0fDvnn-7ZFHc0thFF2WOxWl_YY__OoisnVl1vndbO4LCMkwv6cDzgiJE9zV-86M6gf8XuJ2yA_6iSXAsWjNw8LM46OlXaxjtuId9X39TDUCAt9ZvDdRl2zZ-rjg8j2q_V7CDGHz2pACV-th6ZZa71MHTm97qpVlRrlQPe4X9iZ05TWbddlxjZYqSIOdZ-UXDeHBjLj1sCB6C6YtnBgXThXDWBdX8kUoepohPfaxwApZ4301AiqhNs6vBJysRPesTgoBDxyeKylimBGOJgcoqVoGM7Ij-b1aPqXRbBvRU-Ymw8PIvG6DZmPRv0qkWsqPNdAyFWEuW83smITzgUkZ5rKaScFVotXd2OZOQHHOZq85IJDgP5cq6_o_9PLqGZa-4oRwUAyIct2Fz5X3F_ppNFu-3i0eMqRHhCQfu4kTT7PuSodHR80r5mrMNzJc8VvTu09JlMubPM80blMyXuzmUgpsM3NW7m0l1zh0G6iE2L3o5aauJLdujdt=w1127-h901-no)

