I have counter a problem lately. The bundle size was growing day by day.
Just image an app with about 10 pages have main-bundle size of 1.2mb, when the app grow to about 50 pages, how long a new POTENCIAL customer has to wait to reach the page?

So, with a very serious face, I dive in this problem. And this how I found.

## Fist thing fist: Know where is the main issue
To point it out, we have do do some analyze.
1. Adding 2 line to package.json
* "build:stats": "ng build --stats-json",
* "analyze": "webpack-bundle-analyzer dist/angular-fe/stats.json",

2. Adding package `webpack-bundle-analyzer` by install it in dev dependencies
* npm install --save-dev webpack-bundle-analyzer

If the bundle size, the main*.js file is bigger than 500kb, you are in hell.

## How to deal with it.
1. Check if your files gzipped?
https://medium.com/angular-in-depth/optimize-angular-bundle-size-in-4-steps-4a3b3737bf45

2. :) Take time and a lot of brain shell
- create a proxy server
- adding multi-repo for each page such as auth, my account, blog and home
- adding SSO BE

In short, I adding gzip to server.js file and it loads 5 time faster.