To run the projects tests [Mocha](https://mochajs.org/), [Chai](http://chaijs.com/), [Sinon](http://sinonjs.org/) and [Nock](https://github.com/node-nock/nock) need to be installed:

npm install --save-dev mocha chai sinon nock

The tests should be run from the top level oneview-hubot directory:

./node_modules/.bin/mocha src/test/*.js --compilers js:babel-core/register
