# Fuzzing Wide with Postman 
I recommend using Postman to fuzz wide for vulnerabilities across an API, as the tool’s Collection Runner makes it easy to run tests against all API requests. If an API includes 150 unique requests across all the endpoints, you can set a variable to a fuzzing payload entry and test it across all 150 requests. This is particularly easy to do when you’ve built a collection or imported API requests into Postman. For example, you might you might use this strategy to test whether any of the requests fail to handle various “bad” character. Send a single payload across all API endpoints and check for anomalies.

	Create a Postman environment in which to save a set of fuzzing variables. This lets you seamlessly use the environmental variables from one collection to the next. Once the fuzzing variables are set, just as they are in Figure 9-3, you can save or update the environment.
	At the top right, select the fuzzing environment and then use the variable shortcut {{variable name}} wherever you would like to test a value in a given collection. In Figure 9-4, I’ve replaced the x-access-token header with the first fuzzing variable

![[Pasted image 20261210080906.png]]

![[Pasted image 20261210081009.png]]

Additionally you could replace parts of the URL, the headers or any custom variables you have set in the collection

Replace, found at the bottom left of Postman. Find and Replace lets you search a collection (or all collections) and replace certain terms with a replacement of your choice.

Next, try creating a simple test in the tests panel to help you detect anomalies.

```js
pm.test("status code is 200", function(){
pm.response.to.have.status(200);
})
```
With this test, Postman will check that responses have a status code of 200.

There are several ways to launch the Collection Runner. You can click the Runner Overview button, the arrow next to a collection, or the Run button. As mentioned earlier, you’ll need to develop a baseline of normal responses by sending requests with no values or expected values to the targeted field. An easy way to get such a baseline is to unselect the checkbox
Keep Variable Values. With this option turned off, your variables won’t be used in the first collection run.

When we run this sample collection with the original request values, 13 requests pass our status code test and 5 fail. There is nothing extraordinary about this. The 5 failed attempts may be missing parameters or other input values, or they may just have response codes that are not 200. Without us making additional changes, this test result could function as a baseline.

Now let’s try fuzzing the collection. Make sure your environment is set up correctly, responses are saved for our review, that Keep Variable Values is checked, and that any responses that generate new tokens are disabled (we can test those requests with deep fuzzing techniques). In Figure 9-5, you can see these settings applied.

![[Pasted image 20261210083528.png]]

Run the collection and then look for deviations from the baseline responses. Also watch for changes in the request behavior. For example, when we ran the requests using the value `Fuzz1('OR 1=1-- -)`, the Collection Runner passed three tests and then failed to process any additional requests. This is an indication that the web application took issue with the fuzzing attempt involved in the fourth request. Although we did not receive an interesting response, the behavior itself is an indication that you may have discovered a vulnerability.

Once you’ve cycled through a collection run, update the fuzzing value to the next variable you would like to test, perform another collection run, and compare results. You could detect several vulnerabilities by fuzzing wide with Postman, such as improper assets management, injection weaknesses, and other information disclosures that could lead to more interesting findings. When you’ve exhausted your fuzzing-wide attempts or found
an interesting response, it is time to pivot your testing to fuzzing deep.