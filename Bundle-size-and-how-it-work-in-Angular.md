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
[ ] add lazy load module
[ ] add pre-load for lazy-load module
[ ] add script to reduce style sheet that you are not actually using