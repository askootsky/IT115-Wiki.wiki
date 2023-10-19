# How Online Data is Compromised, and How to Minimize the Damage

By Austin Skootsky

As more and more of our are conducted through computers, smartphones, and other internet-capable devices, we have becom

## What is Online Data?

'Online data' is a broad umbrella term that can refer to any and all information accessible through the Internet. Usually, though, when discussing online data, we are concerned with a subset, 'personal data.' Personal data refers to "any information that relates to an identified or identifiable living individual."  [1](https://commission.europa.eu/law/law-topic/data-protection/reform/what-personal-data_en)

Online personal data can be broadly separated into two buckets: data that is **stored online**, and data that is **generated online**.

### Data Stored Online 
Data stored online refers to personal data that would theoretically still exist even if the Internet did not. Examples include:
* Social security numbers
* Banking information
* Health records
* DMV records
* Academic records    

These are all examples of personal data that are not necessarily created online, but which are now usually stored online in some fashion. For example, nearly every hospital has an online patient portal now, which is only possible by hosting your health information online.

### Data Generated Online  
Data generated online refers to personal data that is specifically produced by and through the use of the Internet, apps, and smart devices. Examples include:
* Browsing history
* Search engine queries
* Smartphone location data
* Amount of time spent on sites
* Device information, such as IP address or screen resolution  
  
In general, any and all activity conducted online *can* be captured as personal data. For example, even minute actions such as where you move your mouse or what you click on may be recorded.

While the distinction between these two types may seem pedantic now, it actually has quite a bit of bearing on how a particular kind of personal data may be compromised and what an individual can, or can't, do about it. For example, several kinds of data stored online, such as medical records, have legal restrictions on who can use and monetize that information, while most kinds of data generated online do not.

## How Does Data Get Compromised?

There are several ways to think about 'compromised data.' We can think about security breaches, situations where information is illegitimately accessed, or we can think about uninformed data collection, where information is gathered and used without real consent.

### Data Breaches
On a basic level, compromised data is information that has been subjected to a security breach. A security breach is when "unauthorized parties gain access to sensitive data or confidential information."  [3](https://www.ibm.com/topics/data-breach)

There are many ways this can happen:
* Card Fraud (CARD)
    * Credit or debit card information is stolen without hacking, such as with a skimming device at an ATM
* Hacking (HACKING)
    * An outsider accesses the information directly
* Insider (INSD)
    * Someone within the organization steals or leaks the information
* Physical (PHYS)
    * A physical version of the information, such as a paper document, is lost, stolen, or leaked
* Portable Device (PORT)
    * A smart device is lost or stolen
* Stationary Computer Loss (STAT)
    * A computer or server is lost, stolen, or illegitimately accessed
* Unintended Disclosure (DISC)
    * The information is released without a hack, physical loss, or other intentional breach, such as private information accidentally getting posted publicly
* Unknown (UNKN)
    * A security breach occurred, but the process is unknown

For those curious, here is a chart taken from [privacyrights.org](https://privacyrights.org/data-breaches) showing how many times each of the above kinds of breaches have been publicly reported within the United States between February 2005 — February 2022:

![](https://i.ibb.co/gPKgXHf/Screen-Shot-2023-10-18-at-10-51-05-PM.png)

Perhaps the most memorable data breach in recent memory was the Cambridge Analytica case from 2018. Facebook agreed to give researcher Aleksandr Kogan access to user data under the impression the information would be used strictly for academic purposes. However, he later sold the information to Cambridge Analytica in violation of Facebook's policies, representing a form of 'Insider' breach. [10](https://time.com/5205314/facebook-cambridge-analytica-breach/)

### Uninformed Data Collection

While uninformed data collection may not fall under a strict definition of 'compromised data,' it still represents a situation in which personal data we may not want known is being collected and used without consent. Furthermore, data collection is big business: in 2018, for example, American companies spent $19 billion on data acquisition and analysis. [2](https://www.wired.com/story/wired-guide-personal-data-collection/) So even though this activity is usually perfectly legal, the extent to which it occurs means it's worth having a critical eye.

One way uninformed data collection occurs is through data brokers, companies that "collect information about consumers, and then sell that data (or analytic scores, or classifications made based on that data) to other data brokers, companies, and/or individuals." [5](https://www.vice.com/en/article/bjpx3w/what-are-data-brokers-and-how-to-stop-my-private-data-collection) Data brokers access all sorts of publicly available personal data, such as property records, marriages, browsing histories, and social media posts, in order to establish data bases of consumer data. Data brokers may be simply buying and selling data, or they may be a subsidiary of a larger company. For example, insurance companies may hire data brokers to investigate individuals who have insurance policies in order to verify whether the policy holder has been truthful about their life.

Another way data is collected without consent is by websites themselves. As mentioned above, [data generated online](https://github.com/askootsky/IT115-Wiki/wiki/How-Online-Data-is-Compromised%2C-and-How-to-Minimize-the-Damage/_edit#data-generated-online) is the information you generate through the use of sites and apps. There are several kinds of trackers that may be used, though this list is not exhaustive: [2](https://www.wired.com/story/wired-guide-personal-data-collection/) [6](https://www.washingtonpost.com/technology/2019/10/31/think-youre-anonymous-online-third-popular-websites-are-fingerprinting-you/)
* Cookies
    * A bit of code deposited onto your browser that follows you across different sites
* Session cookies
    * A type of cookie that stays within a single site to keep track of your usage, such as remembering your shopping cart items
* Session replay scripts
    * A tracker that records everything you do on a site, such as what you clicked on or what you typed
* Fingerprinters
    * A tracker that profiles the device you are currently using, including the type of device, the screen resolution, and your IP address

Currently, there are few to no regulations on how social media companies or other websites collect and use your personal data. For example, fingerprinters can be used without informing the user because technically they just collect data that is already made public through using a web browser at all. However, we should not confuse 'legal' with 'ethical.' It's also worth pointing out that the vast majority of Americans say they are concerned about data collection and think the government should regulate it. [7](https://www.pewresearch.org/internet/2023/10/18/views-of-data-privacy-risks-personal-data-and-digital-privacy-laws/)

Many websites and apps will justify data collection by having a privacy policy. However, from a practical perspective, privacy policies do not really represent informed consent. They are often long, dense, and filled with legal prose an average user will not be able to easily parse. Empirically, we know from survey data that 56% of Americans agree to privacy policies without reading them, [8](https://www.pewresearch.org/internet/2023/10/18/a-deep-dive-into-online-privacy-choices/) even though a majority of those people also say they are concerned about data collection!

![](https://i.ibb.co/17Tw93B/Screen-Shot-2023-10-19-at-2-12-12-PM.png)

The point here is that simply informing the public that data collection is a problem and then offering them privacy policies to accept or deny is not a practical solution that reflects how humans actually operate in the world. Considering that most people do not read or understand privacy policies, data collected under such policies should be considered uninformed data collection.

Lastly, even 'legitimate' companies do not always stay within the legal lines when it comes to data collection. For example, in 2016 Verizon was fined $1.35 million by the FCC for using so-called 'supercookies,' cookies that are difficult or even impossible to clear from your browser. [9](https://iapp.org/news/a/verizon-settles-supercookie-case-with-fcc-fined-1-35m/)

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

[Table of Contents](https://github.com/askootsky/IT115-Wiki/wiki/Table-Of-Contents)

[Home](https://github.com/askootsky/IT115-Wiki/wiki)