**NVM**

Please follow this [link](https://github.com/creationix/nvm) to install the Node Version Manager. This is very helpful for Mac users to avoid permission issues but maybe less important for Windows users.


**Yeoman**

Please follow this [link](https://github.com/Swiip/generator-gulp-angular) to install Yeoman Bower and Gulp. These are the basic tools we need.


**Setup the base project structure**

Create a folder to hold your project and then in the terminal run following command

`$ yo gulp-angular`

Then choose the preferred packages you want to use. When finished try the following command to test everything has been setup correctly.

`$ gulp serve`

If there’s a “node” networking warning please allow it. Depend on what packages you pick during the setup you should see a similar page like this.


**A simple text chat application**

Let’s create a chat application by just modify the main controller and main view. 

User can type a short message in text box (B) and then press the Send button (C) which will clear the text box and display the user input in the message list (A) along with the sender’s name and a time stamp.


**Accept user input**

`<input placeholder=“…” type=“text” />`

[input placeholder](http://www.w3schools.com/tags/att_input_placeholder.asp)


**Accept click event on Send button**

`<button type="button" class=“…” ng-click=“…”>Send</button>`

Before adding method in the controller to handle the click event on the button let’s add a unit test in the main.controller.spec.js so it becomes a test driven development (TDD) practice.

```
    it('should define sendMessage ', function() {
      expect(vm.sendMessage).toBeDefined();
    });
```

Now let’s run all the tests in terminal and see it fail.

`$ gulp test`


**Implement the sendMessage method**

Use the showToastr method as an example and implement the sendMessage method. Inside this method put console.debug(‘sendMessage’); And make sure you see the message “sendMessage” in your browser’s debug console.


**Getting user input into the controller**

Please put following pieces into the right place so we can see the user input in debug console.

```
ng-model=“main.userMessage"
main.sendMessage()
$log
$log.debug(vm.userMessage);
```

Bonus: Can you write a unit test so we know clicking the button will call the $log.debug method?


**Display user input on the page**

```
	<ul>
		<li ng-repeat=“message in main.messages”>
			<span>{{message.userMessage}}</span>
		</li>
	</ul>
```

With the above structure in place we can define the messages variable as an array by,

`vm.messages = [];`

Then push the user message into this array when the send button is clicked.

`vm.messages.push({‘userMessage’ : … });`

Now you can push messages onto the page! :)

Bonus: Please allow user to press the “Enter” key to send the message.


**What comes next?**

We would like to allow user to be able to edit what they have posted. We will define our first directive.