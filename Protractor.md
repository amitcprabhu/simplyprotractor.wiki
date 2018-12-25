## introduction
Protractor is sugar coating over selenium webdriver and javascript. So in simple word protractor is web automation development tool for angular as well as non angular web application. Here the words angular and non angular means all web application. But I specifically used these words angular and non angular just to inform you that protractor and angular both are developed by google. This means the for web UI development angular and same UI is you can automate using protractor by default. So the intention is very simple one can developed web application using angular and start writing automation test using protractor under the same umbrella. But there are some configuration also available so that we can automate non angular application as well. Non angular means here plain web application developed using html and javascript or using other ui development tool like reactjs or vuejs on any other.
### setup
* Open https://www.protractortest.org to get more understanding regarding protractor. </span>

Follow below steps to download in install protractor locally.
* `npm install -g protractor`
* `webdriver-manager update`
* `webdriver-manager start`
### example
Open a new command line or terminal window and create a clean folder for testing.
Protractor needs two files to run, a spec file and a configuration file.
Let's start with a simple test that navigates to the todo list example in the AngularJS website and adds a new todo item to the list.<br />
Copy the following into `todo-spec.js`:<br />
`describe('angularjs homepage todo list', function() {` <br />
  `it('should add a todo', function() {` <br />
    `browser.get('https://angularjs.org');`

    `element(by.model('todoList.todoText')).sendKeys('write first protractor test');`
    `element(by.css('[value="add"]')).click();`

    `var todoList = element.all(by.repeater('todo in todoList.todos'));` <br />
    `expect(todoList.count()).toEqual(3);`
    `expect(todoList.get(2).getText()).toEqual('write first protractor test');`

    `// You wrote your first test, cross it off the list`
    `todoList.get(2).element(by.css('input')).click();`
    `var completedAmount = element.all(by.css('.done-true'));`
    `expect(completedAmount.count()).toEqual(2);`
  `});`
`});`
<br /> <br />
Now create the configuration file. Copy the following into conf.js:<br />
`exports.config = {` <br />
  `seleniumAddress: 'http://localhost:4444/wd/hub',` <br />
  `specs: ['todo-spec.js']` <br />
`};`
<br /> <br />
Now run the test with:
<br />
`protractor conf.js`
