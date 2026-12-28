

# Fake i9 10980hk on Aliexpress

Writing this was inspired by a similar [github post](https://github.com/noaxispoint/Fake-i9-10980HK-Aliexpress-PC)

## Introduction

I have been using Aliexpress for many years, since I moved to Switzerland because the country doesn't have much local suppliers. I'm electronics engineer and I just love tinkering with hobby projects or just repairing things but for that I need access to the components and/or replacement parts which are simply not availalbe in Switzerland.

Today I have learned, not by rumors but own experience, the true collors of Aliexpress. This post is mainly intended for it, so you might as well jump to the second chapter to read right away how much you can trust Aliexpress.

TLDR; it's a fake product, the CPU id string has been modified

![sbc](./pic/sbc.jpg)

On this picture I put it in perspective to roughly equivalent raspberry Pi in Argon NVMe case. It's a quality product in the end, that's where I agree with the other post linked above, but I went the other route, demanded full refund instead of a reduction.

This is a matter of principle. I didn't intend to buy such product so lowering the price by 40% doesn't magically mean that I'll have a product I wanted to buy. I agree that making such discount offer is fair as for some customers that may accidentally be a good offer if by chance they were also in a need for such low power SBC, but otherwise it's a junk that'll collect dust in a drawer. I already have a few similar SBCs so this wasn't appealing to me, besides again "it's a matter of principle", I don't want to make deals with scammers.

The scam consists of modified CPU string in BIOS and preinstalled Windows 11. In reality you get a 1/10th of the computing capabilities. Looking at current price of raspberry Pi SBCs I'm really baffled why someone took the effort to make this scam. A rpi 5 with 16GB ram + Argon case for NVMe is roughly 400 chf, this nice low power x86 SBC was sold for 160 chf. IMO the difference is huge as you can run mainline Linux on the Intel board, whereas rpi relies on patched kernels (that's a shame of pi maintainers!).

I bought it for 186 chf taking version with 2TB drive instead of the base 128GB. This is where I expected a scam but somewhat I took the plunge to test the "lottery". I never buy disks from untrusted sources so I intended to buy a new drive for this SBC anyway, but if the existing one would turn out to be a real 2TB it could be interesting. However I didn't expect at all the CPU would be spoofed.

## The true collors of Aliexpress

TLDR; Aliexpress doesn't care about scams and counterfeit products. I strongly suspect that nowadays there's no human in the customer support process.

![refund history](./pic/refund-history.png)

To begin with it surprised me the platform asked me for a choice why I'm asking for refund/return but didn't provide a choice of anything like "fake product" or "product doesn't match description", therefore the closest one was "item defective or doesn't work" (surely a CPU which doesn't have the speed and number of cores it should have is roughly speaking defective).

I filled the complaint attaching the following pictures (only 5 per posts were allowed) highlighting about the true cpu id, number of cores and iGPU 520 of 6th generation instead of 630 of 10th generation, the seller offered 40% reduction, I demanded again full reduction and Aliexpress closed it as "not enough evidence", WTF?!

![cpu-z](./pic/CPU-Z.png)

![ssd-dead](./pic/bios.jpg)

![task-manager](./pic/task-manager.png)

![cpuinfo](./pic/cpuinfo.png)

![dmidecode](./pic/dmidecode.png)

If such evidence doesn't clearly document the scam and the real hardware than I'll start believing that the Earth is flat. I specifically booted from clean Linux attaching the screenshots to clearly rule out it's not a problem with the pirated hacked Windows.

There was an additional button to apeal about this decision so naturally I took the oportunity, attaching again all the evidence (this time the form allowed me to express longer text and attach more items). I stressed that I'm asking for a technical person to review the appeal. Guess what,

```
Dear Customer,

Thank you for contacting AliExpress regarding your order 3078743015461057.

Regarding this request, we have carefully revisited all the proof provided, and found that the proof is not effective enough to prove your claim.

To better help you solve the problem, it is recommended that you provide a clear picture of the product to show the defects,Or video to show that you install the product correctly then test it working to display that the product cannot function well;if the seller make a counterclaim againse your claim/evidence in the dispute,you may need to show in your evidencethat you are testing the product according to the seller's instructions/advice in order to help us to confirm the problems.Regarding the counterfeit issue, please provide the product logo.

Please reply this email within 48 hours, we would further check for you.

Your kind understanding and cooperation will be appreciated.

Respectfully,

AliExpress Customer Care

www.aliexpress.com
```

Huh, so if they're still playing the game I decided to also check the drive. First simple test of writting anything to fill up the space, I downloaded 1.6GB file, bricked the drive at about 10% of the download.

![ssd-dead](./pic/ssd-dead.png)
![ssd1](./pic/ssd1.jpg)
![ssd3](./pic/ssd3.jpg)

The number from the back of the drive board actually reveals a lot RM1135T_005_M2_2280_4NAND_146BGA_6L_V1.0. This reference board, even if filled with all 4 NAND chips can't physically have 2TB. Looking from the side I'd say it has only one NAND chip behind the sticker, so it could be at best 256GB if the highest capacity chip was used.

Well, yes, I provided this additional evidence in reply, but honestly I don't even believe any human is engaged in the review process so the "Qwen" LLM is just wasting my time following it's master prompt to optimize the platform. TBC...

... So I got the "final" reply

```
Dear Customer,

Thank you for contacting AliExpress regarding your order 3078743015461057.

We are regret to inform that your appeal request was closed.

Regarding this request, we have carefully revisited all
the proof provided, including the newly updated proof and found that the proof is not effective enough to prove your claim. And now this request has exceeded the AliExpress protection period.

Your kind understanding and cooperation will be appreciated.

Note:Please do not reply to this email/message due to reply can not be received in this mailbox.

Respectfully,

AliExpress Customer Care

www.aliexpress.com
```

That is very interesting as when I opened the dispute the protection period was 20 days. I on purpose didn't click the button to confirm receipt not to release the money to the scammer. Magically within less than a week the protection period has been exceeded. Well, and how the heck the email AEbuyerservice@aliexpress.com from where the communication was sent suddenly "cannot receive mails". Yeah, I see, they just put me on spam list, oh well :facepalm: BTW, of course I checked the email headers, it's a legitimate email communication.

Let's not forget what China is, a comunism where The Party can give orders to any business. If you just look at the news about the computer hardware speculation crash in China, about piles of DDR4 memory in stock, etc, literally making many small suppliers from Aliexpress default these days I wouldn't be surprised if Aliexpress received an explicit order to protect such small businesses "at all cost". Therefore making a fake offer to lure customers to buy something they wouldn't buy otherwise even if set right away at the correct -40% price is a strategy that works.

## Closing line

The lack of warranty for products from China (well, especially a real waranty you could realistically exercise) made me always do only necessary purchases which I can't do locally, but over the years I build up trust to the platform. I'm not saying the ~200 chf was a lot to my budget nor the opposite that I wouldn't bother at all throwing it away, but I'm glad the platform reset my expectations at low loss. There's stil many honest hard working sellers on it selling things I need so realistically I'm not going to stop using it, but yeah, it's a bitter taste knowing that they protect scammers.

UPDATE: With the "final" answer from Aliexpress, added inline above, I'm not sure so no, I'm sad but I won't buy anything on Aliexpress until their reputation gets better. I've just found r/Aliexpress with tons of complains which upon quick scan have one thing in common, the platform became really bad this autumn. It's sad, but I guess the geo political situation put a stress at China. First USA tariffs, then EU surcharge demotivating EU customers, also the global mess with the Iraq war which made all the shipments more expensive... these are bad times. Let's hope it won't got any worse :fingerscrossed:
