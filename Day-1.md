# PHP Questions

## 1. WP_Query me meta_query ka structure 
- Meta query is a array of conditions based on the custom fields or post meta, which is used in the wp_query for filtering the post. structure of this looks like an array has a key relation having one operator from or and and then next item will be a array having key, value, compare and type. 

## 2. Nonces ka use kyu hota hai? 
- Nonces are like a number used once. Nonces are a security token which is used to prevent the CSRF attack on website. if any malicious website try to perform an action by using hte stored cookies in browser then in the wordpress enviorment nonce will be verify based on the result of nonce verification action will be execute like if nonce verification passed thenaction will be performed. in short nonce is used to verify that the request is performed by an authorised user or third party website. 

## 3. Custom Post Type register_post_type ke minimum arguments 
- While registering a new post type we need to pass atleast two arguments label and public. label is used as a name of the post type to display in the admin and public is used to handle the visibility and accesbility of this post type in admin panel and at front end side for users.

## 4. add_action vs add_filter 
- Here are two types of hooks in the wordpress, action and filter. action is used for executed any action on the specific event like hit an api on publish a new post. In action no return just only execute an additional execution. Filter hook is used to modify the existing data before sending to the front end side like i have name vikash in DB as a male gender then based on gender at front end I can display mane as Mr. Vikash. Here we will modify the data and return.

# JS Questions

## 5. map(), filter(), reduce() ka difference short me batao. 
- these all are the function of javascript those used for perform the actions on an array. map is used for create a new array from an array by modifiying the data. filter is used for create a new array by filter an array. reduce is used for get a single data from an array like we have an array of number and want to get sum of these then will use reduce.

## 6. JavaScript me closure kya hota hai? 
- Closure means in the Javascript an inner function can access the variables of outer function and remember them after completed execution.

## 7. Promise aur async/await ka flow explain karo. 
- Promise is a javascript object of a future results of an asynchronous operation. Promis started from the pending state then opertaion completed and result may be success or rejected, for success we will handle from .then and reject handled by using .catch - Asynchronous is a clear format of promise, when we defined a function async then it is return a promise, here we will handle resolve in try and error in catch