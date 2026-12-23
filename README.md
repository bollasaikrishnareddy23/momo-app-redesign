# momo app redesign

I'm an international student in Taiwan and I shop on momo. Finding a product is easy enough. The hard part is the price. The app is in Chinese, with lots of discounts and bank offers, so I usually ask my Taiwanese friend to check what I'll really pay.

So I tried redesigning it. This is my own concept project, momo has nothing to do with it.

Full case study: https://bollasaikrishnareddy23.github.io/momo-app-redesign/

## What I found

I checked the iPhone 18 Pro page on 23 December 2026 and counted six different amounts of money. Only $43,400 is what you pay that day. The others are the old price, the discount, a prize draw, a member offer and the most you can get from bank and site offers.

I also got stuck in a few other places:

- a pop-up covers the home screen when you open the app
- in the filter, price comes after 19 other buttons
- I couldn't find any option to change the language

## Before and after

| Screen | momo | My version |
|---|---|---|
| Home | <img src="img/old-home.webp" width="220" alt="momo home screen with a pop-up"> | <img src="img/new-home.webp" width="220" alt="My home screen"> |
| Filter | <img src="img/old-filter.webp" width="220" alt="momo filter screen"> | <img src="img/new-filter.webp" width="220" alt="My filter screen"> |
| Product | <img src="img/old-product.webp" width="220" alt="momo product page"> | <img src="img/new-product.webp" width="220" alt="My product page"> |

I also added a screen for bank rewards. With an E.SUN Bank card and instalments, you pay $43,400 now and get $1,500 back later, so it really costs $41,900. I wanted both numbers there, because the reward doesn't come off when you pay.

<img src="img/new-bank.webp" width="260" alt="My bank rewards screen">

## Feedback

I showed the screens to my Taiwanese friend. He said they were clear and neat, but the language setting would be better in a separate settings page at the top right. So I moved it.

I haven't tested it with users yet. The plan is in [test-plan.md](test-plan.md).

## How I made it

I made the screens in Figma. I used Claude (AI) to help review the app, draw the screens and build the case study page. I chose what to fix, and checked the prices and offers with my friend.

Prices are in NT$. The iPhone 256 GB price and offers are real, the other products and numbers are samples. Icons are from [Phosphor](https://phosphoricons.com). The momo name, screenshots and product photos belong to their owners.

Bolla Sai Krishna Reddy, [LinkedIn](https://www.linkedin.com/in/bolla-sai-krishna-reddy-b20866193)
