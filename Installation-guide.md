# Installation Guide for Windows Server 2012 R2

## Getting the Web Server configurations ready

The general server roles and configurations were mentioned on the previous chapter. On this chapter the essential moves before the application's deployment will be discussed in order to set up the IIS server's environment correctly.

1. We run the Internet Information Services (IIS) Manager to get access to the web server's current state and configuration.

2. The first thing we want to do is to create a new "Application Pool" named ".NET Core" that does not have .Net CLR managed code.

![Setting up our application pool](https://lh3.googleusercontent.com/Lo-hQ6BUetWW28SLLd5Og1AiEpafrFw1ISA9GYT_-wPpro6DjH1l7Rs0lYftKrLgzyb8I6M-EjEqBxFA-RaHyUjZMPiFzXEa4TfT5J4HVL_9Wjq1nqCjh-ikSpotBZPPcy6S5fH7DD4QA83rBTxwVVhNEwg5DWBYZDtc34F2fEOjJNe60N6H53OBP23WXb4vG9NjO9B6iFmcAZ5f-FB1JfP_wtcdpSaTNAheIm33PmHsnoC7rsd3M4QB1q1OApQs_O_MchqMvpPBM53kI6hnknuHglc5cxiwiobyXAPmy57im02c_tSju_jmXxu4MGqdmyOXX1HAYzRWuttrri2yf1DvitZ_FkxSjKsdZ1T2mIt_hEGSLTG7ESx59FRfQIYkIXYUk27qPCfdIUPu7b4hgU-BSBBciW8EsoGAUTO1v1omP5b45I6Qut-PJ2IL00sDkpwv0Uk7l43-m-e54PIAgnzRxT2yTq86wxPPySN9ImfULKusVlI6pawPYtn5HjEMJqGwmZTzANG7Lq7y4vxFQORC7AefuSH2tbRCwTeomYgKlz7o3SALT24seVL8AMWiX-bMG3be9OECLyMDJxTIBlgBPl-PO4qHhBFvDAUz_0ZlFHdPker5a1jM=w1127-h901-no)

3. After our new application pool is configured, we go on to create a new empty web site on our server. We name it "FoxconnTest" and choose the newly created ".NET Core" as our application pool. After that we move on to configure the site's physical path, where our application will be published through Visual Studio and bind it to our server's IP address and desired port.

![Creating our new website](https://lh3.googleusercontent.com/T1G0lwoJiIDnIL5b5sRDOyuSZVEweRPpE_bzUBsIOH7k-n6c0qEJsmLvGzYqV8PblJwAx9crbxWW9p2CZTkI44uVRqQ1__PV0Yhz5MF2kzMkS6d9GffGAGpMpgBtcsOdqa0fDvnn-7ZFHc0thFF2WOxWl_YY__OoisnVl1vndbO4LCMkwv6cDzgiJE9zV-86M6gf8XuJ2yA_6iSXAsWjNw8LM46OlXaxjtuId9X39TDUCAt9ZvDdRl2zZ-rjg8j2q_V7CDGHz2pACV-th6ZZa71MHTm97qpVlRrlQPe4X9iZ05TWbddlxjZYqSIOdZ-UXDeHBjLj1sCB6C6YtnBgXThXDWBdX8kUoepohPfaxwApZ4301AiqhNs6vBJysRPesTgoBDxyeKylimBGOJgcoqVoGM7Ij-b1aPqXRbBvRU-Ymw8PIvG6DZmPRv0qkWsqPNdAyFWEuW83smITzgUkZ5rKaScFVotXd2OZOQHHOZq85IJDgP5cq6_o_9PLqGZa-4oRwUAyIct2Fz5X3F_ppNFu-3i0eMqRHhCQfu4kTT7PuSodHR80r5mrMNzJc8VvTu09JlMubPM80blMyXuzmUgpsM3NW7m0l1zh0G6iE2L3o5aauJLdujdt=w1127-h901-no)

Our server is now ready to accommodate our web application. The next step is to go back to our Visual Studio solution and publish it on the web server.

**Warning:** Make sure the site's physical folder grants read permission to the "IIS_IUSRS" user group, otherwise an "insufficient permissions" error will occur.

## Publishing the solution to the Web Server

So far we have configured our Web Server and now we are ready to take the next step to implement our application. 

1. We open the "FoxconnTest.sln" on Visual Studio 2017 and we now have to configure the publish settings. This can happen by right clicking the "FoxconnTest" web application and selecting the "Publish" option.

![Starting to publish the web application](https://lh3.googleusercontent.com/0jrBoAZgSIANqiNS2jikoYi6ZDaFVRjzCi2K7BEk9yELorGilUes17nSk_VKHVWahIdxVeumngDGsWsqb2W8XfVAB1EBYqbAQiNEWNAnHb7_avfVRDnnrIW2wBPWlJhscpuhp0heold9xxAvNOJHuTE2ydF2psU_PSdrdCtmMt0rQrdO7gQxLUi1PxdKDmwItcoZiUJHCSvo_WomXheRLLYCJSFCDQli0UmUcGfOz7JT3suZOyFgLgNTpRU6Am3mUym94nzKZi6MlCL57Yd4qUQSTsPcDqLmJ1Sy8EbTkieE9kJZ4b1XtjQ4Ej8Ie0mrB56yLwV71pkO7oBgzJbsc8tARO46uNS-SsXaNqT40qCZGICtuOn2-qR34k2c4BPFlqcck8naidZ-IupvMpB75THHLqtpMG-BQqw0XSDQtux5kXUQRFNw2g69qxXvVN_uWBXbzudPqRnoVGA3ptUwuUSVDIv9AtuneZ7USABwg7Ui0z-vid7g2RcZGqncGZWnWe8wIueLU1SZD7PPBXyBMlbG-fa-kWGlxF-HgJUqfzHppbnjVAkNIT00VbwDkTfscdf_rqpXULJu4HN5coj8ZtqCKD4KiYszIDkRFQRzkkUtMpsKHqrrNZFZ=w1663-h901-no)


2. Now we have to configure the publish settings for our application. On the "Connection" screen, we choose "Web Deploy" as our method and then we move on to configure our destination server's credentials. For the example, my web server's IP was 192.168.1.8 and then my Administrator's account credentials were passed on the wizard.

**Important notice:** The "Site Name" must EXACTLY match the website's name we configured on our server, otherwise a "site not found" error will occur when we try to publish our application.

![Publish settings configuration](https://lh3.googleusercontent.com/1IOTmDkDuniUnviWzrWuaa5oCScoXdmjBCf-y8deHJlEtAJ4GfiARUJAW01nmTN3PxY0zBYIrsMEE8-U3bMyoFhvi-jgdYqmCbZtc9iie-b92molMu05frQyGVnqKDMjahaKTbJWYgt1jM6LpzeT4D2eWPxml5ETa6fAUbK9iWIe1rvrmgVc8EfMBLPtSvrfSeiOC6LA9yQK6y3Dd8PcuvSwTSFTB2FZWug8s2-ZO-G-26JsTnp5zrBAOesrs6xRr4ysaAlPWc3JAdGU4_9rkQSexW1xK4CW7oSg_KKD2us-25-xmyeR_64B7yVcZcBRRbBQWR2lKCxjeSZSI-YCQH5A4ZEKwUog8qCO-F_vFYLVFrHNCEtqgV6VqHhKTbmjhP0aJeqf6ULyFLAW4f3-S75zL_5QIbH4NoKppLuVFnOC9AZWSr5Fq9kxXDLOZgzLhoQ8YItUxlw-5jclp0tjFPK1Rdg7Ip0AUvMLU_-AEIUMn4g4ybYeW4N-oCktJociHAbI72A53kIytKLZriiNS2sWSPb9FRr9bubAKAZiS4IszLe6i-vakzhH_BIXpZRuBKItj5a0MYOLJwKquGQ3Zrm8HMdxPm1Ha2MiSd5CCqdBTlY53QPBAD4L=w1663-h901-no)

3. The next step is to configure our publish settings. We can either choose a debug or a release edition of the software we are going to publish. For the "Target Framework" option I chose the "netcoreapp 1.1" because it is the .NET Core runtime framework that I have installed on my server. We click "Save" and we proceed to publish the application to our server.

![Final Configurations](https://lh3.googleusercontent.com/o8qL9DUIEfX3PlwXbjM9iwIOYaSBkltrUHmeAwmWdWp23u84eU-58NRzoMvGT2JSzS-YhTGeN374JGlNQSb1_5yKoF92EQ8Rcsk6Gchy0aGSspf0nQbCpHdg7GU0tjgutRDGFuBsKDLDPEIjjhBpsDyxjizX2d_N8FiLNz2OG4HVdY3MMMycY4joH2h6FmMGzDcbAG9J-LDV-pPTsiygLCKWJd9vvPe4z_63yUjLTsnhKd_NCDvQkf9PlFjOgd47Xjnkz1-RlavU4b0yf5gRsfFl4zrr615YdxJntM-8m2oVKFZLo-7NLiyxHqxg_80cIZscABbjaqZJqevMU9VMnxbJrPhvyWudtShcgYglBv0_1B7pkmHogyKZbKtY47JB0V1C8QtC99iuPFQu6AXd7FNzx24nJ3Ayr498ryuPe6QMc777m8KQADlDnfS4XNtDjQzxXCEgv0EJzS1DSfMpoio6Z-j0WAC0__rKfnlzwG_IQzkPxDjvto7JIT8rWHNTYUIVijf9sl9EonF4JBCvK6-JYEU9MWqAAnpKlHCKBD-sQiIqJasuog4BGY4j_BAvMj2A_9KVOI0c6YTk-2B6pflRU6N7tf_fpnzUcoGM1VtAViaelTpXbX5H=w724-h559-no)


4. Our application is now published on our web server and if the process was followed correctly, we should be able to use it on a browser's window. 

![The application is now online](https://lh3.googleusercontent.com/Yc2lo7GeYnEuBScLCTAFt4K0LfMI6Fg4Jr60we2gXQknRNRoMZNkF_If_Su9dsv9XY9saEzNAllajsYkAVl5q6k2klOldWC5OgsWDfC1TJucJuKWaqncv95puDGVXmY7TO-6qzhcs2fSOX_xsf5Hm6kcDc_gCOgT0cxTICsDFXIs3tt9AI2aMmVT28QUgtPh_8u_N_SgcLjsa0F03ZlMZXOSFLfx-9ZrWJOS3I-tUiTDZYXjudZhIe2wO0I1nb8Yjb0eaN-S6aKrRKxPpMNi_TJxHV51Syju6JoGna9VrylPf_ZLBD1k9O4we3Rd7CqJkw8kxBga3hrku6NTkJmEFrNqkiEDsRpHu7rgyMKyqYW92BWNgRu_uEfNRc5FL6ANacjpmS7Qwaf74STebMAc9jPYbWD-4wGG57EXysFbabyz4ZdfT2g0vZsKPqGCrdtPpGsuqgVgANyvn15CFW-AQC9upmicvzLyHkEJ4xQZ0ovEfXwL22NVFTCmWz6fzj5O9K0cbiDbWEmKgw1gE_RooOGwfmFafNR-yyUbsO4vPFKw1E1dnho5KjRnA6iZxB-tqYtu-SkFcvcDxbntCbONZ0k0ctt-XKU0ABoHp--rk1Ydqb-66NwPg8Ip=w1782-h901-no)


