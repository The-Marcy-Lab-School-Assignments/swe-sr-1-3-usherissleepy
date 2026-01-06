# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:

- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf).

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

The indexOf function looks for a certain element in an array and returns the first index it finds, or -1 if it doesn't. It cannot identify complicated situations or NaN since it compares data using strict equality (===). FindIndex, however, offers far greater flexibility by taking a callback function and returning the index of the first element that meets a criteria. For simpler searches, such as finding a specific word or number, you would use indexOf.  For condition testing, like locating the first number larger than 10, you would use findIndex. For example, `['a','b','c'].indexOf('b')` returns 1, while `[5, 12, 8].findIndex(num => num > 10)` returns 1 because 12 is the first number greater than 10. In conclusion, indexOf is simpler and faster for exact matches, but findIndex is better for more complex searches.
