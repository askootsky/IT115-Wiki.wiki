# How Online Data is Compromised, and How to Minimize the Damage

By Austin Skootsky

## What is Online Data?

'Online data' is a broad umbrella term that can refer to any information accessible through the Internet. Usually when discussing online data, we are concerned with a subset, 'personal data.' Personal data refers to "any information that relates to an identified or identifiable living individual."  [1](https://commission.europa.eu/law/law-topic/data-protection/reform/what-personal-data_en)

Online personal data can be broadly separated into two buckets: data that is **stored online**, and data that is **generated online**.

### Data Stored Online 
Data stored online refers to personal data that would still exist even if the Internet did not. Examples include:
* Social security numbers
* Banking information
* Health records
* DMV records
* Academic records    

These are all examples of personal data that are not necessarily created online, but which are now often stored online in some fashion. For example, nearly every hospital has an online patient portal now, which is only possible by hosting your health records online.

### Data Generated Online  
Data generated online refers to personal data that is specifically produced by and through the use of the Internet, apps, and smart devices. Examples include:
* Browsing history
* Search engine queries
* Smartphone location data
* Amount of time spent on sites
* Device information, such as IP address or screen resolution  
  
In general, any and all activity conducted online *can* be captured as personal data. For example, even minute actions such as where you move your mouse or what you click on may be recorded.

While the distinction between these two types may seem pedantic, it actually has quite a bit of bearing on how a particular kind of personal data may be compromised and what an individual can, or can't, do about it. For example, several kinds of data stored online, such as medical records, have legal restrictions on who can use and monetize that information, while most kinds of data generated online do not.

## How Does Data Get Compromised?

There are several ways to think about 'compromised data.' We can think about security breaches, situations where information is illegitimately accessed, or we can think about uninformed data collection, where information is gathered and used without real consent.

### Data Breaches
On a basic level, compromised data is information that has been subjected to a security breach. A security breach is when "unauthorized parties gain access to sensitive data or confidential information."  [3](https://www.ibm.com/topics/data-breach)

There are many ways this can happen:
* Card Fraud (CARD)
    * Credit or debit card information is stolen without hacking, such as with a skimming device at an ATM
* Hacking (HACKING)
    * An outsider accesses the information directly, such as someone knowing your account password
* Insider (INSD)
    * Someone within an organization steals or leaks the information
* Physical (PHYS)
    * A physical version of the information, such as a paper document, is lost, stolen, or leaked
* Portable Device (PORT)
    * A smart device is lost or stolen
* Stationary Computer Loss (STAT)
    * A computer or server is lost, stolen, or illegitimately accessed
* Unintended Disclosure (DISC)
    * The information is released without a hack, physical loss, or other intentional breach, such as private information accidentally getting posted publicly
* Unknown (UNKN)
    * A data breach occurred, but the process is unknown

For those curious, here is a chart taken from [privacyrights.org](https://privacyrights.org/data-breaches) showing how many times each of the above kinds of breaches have been publicly reported within the United States between February 2005 and February 2022:

![](https://i.ibb.co/gPKgXHf/Screen-Shot-2023-10-18-at-10-51-05-PM.png)

Perhaps the most memorable data breach in recent memory was the Cambridge Analytica case from 2018. Facebook agreed to give researcher Aleksandr Kogan access to user data under the impression the information would be used strictly for academic purposes. However, he later sold the information to Cambridge Analytica in violation of Facebook's policies, representing a form of 'Insider' breach. [10](https://time.com/5205314/facebook-cambridge-analytica-breach/)

### Uninformed Data Collection

While uninformed data collection may not fall under a strict definition of 'compromised data,' it still represents a situation in which personal data we may not want known is being collected and used without consent. Furthermore, data collection is big business: in 2018, for example, American companies spent $19 billion on data acquisition and analysis. [2](https://www.wired.com/story/wired-guide-personal-data-collection/) So even though this activity is usually perfectly legal, the extent to which it occurs means it's worth having a critical eye.

One way uninformed data collection occurs is through data brokers, companies that "collect information about consumers, and then sell that data (or analytic scores, or classifications made based on that data) to other data brokers, companies, and/or individuals." [5](https://www.vice.com/en/article/bjpx3w/what-are-data-brokers-and-how-to-stop-my-private-data-collection) Data brokers access all sorts of publicly available personal data, such as property records, marriages, browsing histories, and social media posts, in order to establish data bases of consumer data. Data brokers may simply buy and sell data directly, or they may be a subsidiary of a larger company. For example, insurance companies may hire data brokers to investigate individuals who have insurance policies in order to verify whether the policy holder has been truthful about their life.

Another way data is collected without consent is by websites themselves. As mentioned above, [data generated online](https://github.com/askootsky/IT115-Wiki/wiki/How-Online-Data-is-Compromised%2C-and-How-to-Minimize-the-Damage/_edit#data-generated-online) is the information you generate through the use of sites and apps. There are several kinds of trackers that may be used to record your activity, though this list is not exhaustive: [2](https://www.wired.com/story/wired-guide-personal-data-collection/) [6](https://www.washingtonpost.com/technology/2019/10/31/think-youre-anonymous-online-third-popular-websites-are-fingerprinting-you/)
* Cookies
    * A bit of code deposited onto your browser that follows you across different sites
* Session cookies
    * A type of cookie that stays within a single site to keep track of your usage, such as remembering your shopping cart items
* Session replay scripts
    * A tracker that records everything you do on a site, such as what you clicked on or what you typed
* Fingerprinters
    * A tracker that profiles the device you are currently using, including the type of device, the screen resolution, and your IP address

Currently, there are few to no regulations on how social media companies or other websites collect and use your personal data. For example, fingerprinters can be used without informing the user because technically they just collect data that is already made public through using a web browser at all. However, we should not confuse 'legal' with 'ethical.' It's also worth pointing out that the vast majority of Americans say they are concerned about data collection and think the government should regulate it. [7](https://www.pewresearch.org/internet/2023/10/18/views-of-data-privacy-risks-personal-data-and-digital-privacy-laws/)

Many websites and apps will justify data collection by having a privacy policy. However, from a practical perspective, privacy policies do not really represent informed consent. They are often long, dense, and filled with legal prose an average user will not be able to easily parse. Empirically, we know from PEW survey data that 56% of Americans agree to privacy policies without reading them, even though a majority of those people also say they are concerned about data collection! [8](https://www.pewresearch.org/internet/2023/10/18/a-deep-dive-into-online-privacy-choices/)

![](https://i.ibb.co/17Tw93B/Screen-Shot-2023-10-19-at-2-12-12-PM.png)

The point here is that simply informing the public that data collection is a problem and then offering them privacy policies to accept or deny is not a practical solution that reflects how humans actually operate in the world. Considering that most people do not read or understand privacy policies, data collected under such policies should be considered uninformed data collection. Furthermore, many websites and apps are more or less necessary to function in today's world, so the idea that a user really has an option about whether they want to consent to the policy is questionable.

Lastly, even 'legitimate' companies do not always stay within the legal lines when it comes to data collection. For example, in 2016 Verizon was fined $1.35 million by the FCC for using so-called 'supercookies,' cookies that are difficult or even impossible to clear from your browser. [9](https://iapp.org/news/a/verizon-settles-supercookie-case-with-fcc-fined-1-35m/)

### One Other Consideration
While it's easy to criticize companies for collecting and selling personal data, we should keep in mind the economics at play. Companies like Meta provide apps and services like Facebook and Instagram at no-cost to the user. However, developing and maintaining web services costs time and money; these companies *do* need to get revenue from somewhere, and they get it from monetizing user data. Meta's customers are not their users. Their customers are other companies who will pay for access to Meta's user data.

Put succinctly: If a service is free for you to use, then that means *you* are the product.

## What Can We Do?

So, how can try to protect our personal data online? Let's take a look at several different approaches and analyze their upsides and downsides.

### Account Security
The first step is practicing proper account security. This can include:
* Using long, unique passwords for all of your online accounts
    * Because remembering so many passwords can be difficult, many now recommend using a password manager [11](https://www.forbes.com/advisor/business/are-password-managers-safe/)
* Enabling 2-factor authorization when available
* Managing privacy settings for each site you use
    * Many sites where you create an account will have a 'Security and Privacy' setting where you can configure how your information is shared
    * Most sites now give you an option to opt-out of cookies that are not 'strictly necessary' for the site to function

Exercising your ability as a user to protect your account and your data is a good first step, but this advice only applies to situations where you have an account and where the site affords you those options.

### Incognito Browsing
Despite its name, incognito browsing does not do much to protect your data online.

When you close an incognito browsing window, your browser will immediately clear the browsing history, the cache, and the cookies from that browsing session. But, this *only* clears the data from your browser on your device. Any sites you visited would still collect all the data they would normally, and your Internet service provider can still see your activity.

Essentially, incognito browsing only protects your browsing history from other people who might later use your device.

### VPNs
Virtual private networks, or 'VPNs,' are an increasingly popular Internet browsing tool that is often marketed as a way to protect your personal data and anonymize you while you browse. However, it's important to keep in mind that VPNs are quite limited in what they can accomplish.

Essentially, what a VPN actually does is 'spoof' your IP address by rerouting Internet traffic through the VPN provider's servers. This specifically prevents someone from tracing your IP address. [12](https://www.howtogeek.com/753661/vpn-myths-debunked-what-vpns-can-and-cannot-do/) You can think about it sort of like a PO Box: Instead of having mail sent directly to your home address, you have it sent to a PO Box first, and then afterwards the mail is forwarded from the PO Box to your home. This means that the sender only saw the PO Box and not your home address.

While this does protect your IP address, it does not protect from many other forms of online data tracking. For example, a fingerprinter will still be able to collect most of your device's data, and if you log into any accounts, such as a Google or Facebook account, your online activity will still be recorded by those accounts.

Additionally, keep in mind that the VPN provider also has access to your browsing activity now. While the vast majority of VPNs pledge that they do not keep logs of user data and activity, that is ultimately something you are taking on faith.

If you do want to use a VPN to anonymize yourself online, consider using the VPN in conjunction with an incognito browser so that you are automatically logged out of all your accounts when you begin browsing, and do *not* log into any accounts during the session.

### Tor Browser
Arguably the best method for nigh-anonymous web browsing is the Tor browser, a web browser developed by the nonprofit organization The Tor Project.

Tor works similarly to a VPN, but instead of simply spoofing your IP address, Tor routes your traffic through 3 random servers in the entire Tor network before letting it out to the public Internet. [13](https://tb-manual.torproject.org/about/) To continue the mail metaphor, instead of having a PO Box, Tor is like having mail sent to three different random addresses in the United States before having the mail finally sent to you.

When using Tor, your ISP cannot track your activity, and the sites you access will not be able to identify you. Additionally, Tor is designed to also prevent other tactics like fingerprinting that a normal VPN does not account for.

However, while using Tor, you still need to keep in mind that you cannot log into any accounts nor can you directly download anything if you want to preserve your anonymity for the browsing session.

### Be Wise About Whom You Trust
Another way to keep your data safe is to think critically about which companies and sites you use. If an organization has a history of data breaches or scandals about how data is used, your best course of action may be to simply distance yourself from that website or company to the extent you can.

However, often we do not have a practical option about whether to use a particular site or company, and this advice is only usable *after* a problem has occurred. Ideally, we'd like to be proactive about safeguarding out data.

### Engage in Political Activism
As mentioned in the section on [uninformed data collection](https://github.com/askootsky/IT115-Wiki/wiki/How-Online-Data-is-Compromised%2C-and-How-to-Minimize-the-Damage/_edit#uninformed-data-collection), personal data collection and monetization is largely legal.

Instead of engaging in an escalating arms race between users and data companies, we can instead apply political pressure to legislators to regulate when and how data is collected and used. We know this is possible because the European Union, in contrast to the United States, has already passed several pieces of legislation aimed at giving European citizens the right to control their personal data. [14](https://commission.europa.eu/law/law-topic/data-protection/data-protection-eu_en)

There's no reason that we cannot achieve similar political gains in the United States, especially when we consider, as mentioned [above](https://github.com/askootsky/IT115-Wiki/wiki/How-Online-Data-is-Compromised%2C-and-How-to-Minimize-the-Damage/_edit#uninformed-data-collection), there is an incredibly high-level of bi-partisan support for government action on this issue! [7](https://www.pewresearch.org/internet/2023/10/18/views-of-data-privacy-risks-personal-data-and-digital-privacy-laws/)

![](https://i.ibb.co/LnydSJC/Screen-Shot-2023-10-19-at-3-23-44-PM.png)

***

### References

1. https://commission.europa.eu/law/law-topic/data-protection/reform/what-personal-data_en
2. https://www.wired.com/story/wired-guide-personal-data-collection/
3. https://www.ibm.com/topics/data-breach
4. https://privacyrights.org/data-breaches
5. https://www.vice.com/en/article/bjpx3w/what-are-data-brokers-and-how-to-stop-my-private-data-collection
6. https://www.washingtonpost.com/technology/2019/10/31/think-youre-anonymous-online-third-popular-websites-are-fingerprinting-you/
7. https://www.pewresearch.org/internet/2023/10/18/views-of-data-privacy-risks-personal-data-and-digital-privacy-laws/
8. https://www.pewresearch.org/internet/2023/10/18/a-deep-dive-into-online-privacy-choices/
9. https://iapp.org/news/a/verizon-settles-supercookie-case-with-fcc-fined-1-35m/
10. https://time.com/5205314/facebook-cambridge-analytica-breach/
11. https://www.forbes.com/advisor/business/are-password-managers-safe/
12. https://www.howtogeek.com/753661/vpn-myths-debunked-what-vpns-can-and-cannot-do/
13. https://tb-manual.torproject.org/about/
14. https://commission.europa.eu/law/law-topic/data-protection/data-protection-eu_en

[Table of Contents](https://github.com/askootsky/IT115-Wiki/wiki/Table-Of-Contents)

[Home](https://github.com/askootsky/IT115-Wiki/wiki)