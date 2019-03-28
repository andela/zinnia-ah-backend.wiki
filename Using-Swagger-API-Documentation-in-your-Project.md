# Using Swagger API Documentation in your Project

#### THIS IS NOT A GUIDE ON HOW TO INSTALL OR CONFIGURE SWAGGER.

#### The syntax used in writing API documentation for this project.

| SYNTEX | DESCRIPTION |
| ------ | ----------- |
| @swagger | start tag, must be placed before defination of any api comment |
| $ref: '#/defination/{group}'| used to reference api defination group |
| parameters: | specify the parameters that an api should use for request testing. |
|  - name:  {inputName} | specify the name for an input parameter. |
|    description: {description} | describe the above input parameter. it's optional |
|    required: [true/false] | specify is the input about is required. if not specified it returns false |
| ------ | -------- |
| responses: | list all the expected response type |
| {responsecode}: | specify the response code e.g. 200: |
| description: | response message description. e.g. User Created successfully |
| ------ | -------- |
| request: | specify request body type |
| content: | specify the content type to be sent |
| - {content/Type} | specify the content type as above. e.g: - application/json|
| ------- | ------- |
#### Parameters are optional, so it can be omited.

To allow swagger-jsdoc to compile a comment, the comment must follow the [jsdoc](http://usejsdoc.org) comment style and *@swagger* description should start the comment.
``` 
/**
* @swagger
*   api defination
*   continues on
*     and on
*/
```

the *@swagger* comment, should be followed by the API path `/api/v1/some/awesome/route` and the method to be used for request `POST, GET, DELETE, PUT, PATCH, etc.`.
```
/**
* @swagger
* /api/v1/login
*   patch:
*/

```
| Methods | description |
| ------- | ----------- |
| apiPath | the actual route Path for your api. ie. `/api/v1/users/login` |
| method | the request methods to be used. e.g **POST, GET, PATCH, DELETE, etc** |
| group | |
| routeDescription | a short description of what the API route does e.g users can authenticate users session |
| responseType | expected response content type. eg. application/json |
| inputName | specify input name, if needed |
| inputDescription | describe input, what does the input do |
| responseCode | the status code for the expected response. i.e: **200:** |
| responseDescription | the description of the expected status code |

## Sample Template
```
/**
 * @swagger
 * {apiPath}:
 *   {method}:
 *     tags:
 *       - {group}
 *     description: {routeDescription}
 *     produces:
 *       - {responseType}
 *     parameters:
 *       - name: {inputName}
 *         description: {inputDescription}
 *         in: body
 *         required: {inputRequired}
 *
 *         schema:
 *           $ref: '#/definitions/{group}'
 *     responses:
 *       {responseCode}:
 *         description: {responseDescription}
 *       400:
 *         description: Bad request.
 *       401:
 *         description: Authorization information is missing or invalid.
 *       404:
 *        description: A user with the specified ID was not found.
 *       5XX:
 *        description: Unexpected error.
 */
```

***
### Example of use case:
```
/**
 * @swagger
 * /api/users:
 *   post:
 *     tags:
 *       - tags
 *     description: Creates a new user
 *     produces:
 *       - application/json
 *     parameters:
 *       - name: tarun
 *         description: user object
 *         in: body
 *         required: true
 *         schema:
 *           $ref: '#/definitions/user'
 *     responses:
 *       200:
 *         description: Successfully created
 *       400:
 *         description: Bad request.
 *       401:
 *         description: Authorization information is missing or invalid.
 *       404:
 *        description: A user with the specified ID was not found.
 *       5XX:
 *        description: Unexpected error.
 */
```
***
 /**
 * @swagger
 * definition:
 *    default:
 *    users:
 *    profiles:
 *    articles:
 *    tags:
 */
```

```
/**
 * @swagger
 * /api/users:
 *   post:
 *     tags:
 *       - tags
 *     description: Creates a new user
 *     produces:
 *       - application/json
 *     parameters:
 *       - name: tarun
 *         description: user object
 *         in: body
 *         required: true
 *         schema:
 *           $ref: '#/definitions/user'
 *     responses:
 *       200:
 *         description: describe 200
 *       400:
 *         description: describe 400
 *       401:
 *         description: describe 401
 *       404:
 *        description: describe 404
 *       5XX:
 *        description: describe 5XX 
 */
```
/**
 * @swagger
 *
 * /api/v1/welcome:
 *   get:
 *     description: Default Welcome Message
 *     produces:
 *       - application/json
 *     request:
 *         content:
 *         - application/json
 *         schema:
 *           type: array
 *           items:
 *         $ref: '#/definitions/default'
 *     responses:
 *       200:
 *         description: welcome message
 *       400:
 *         description: Bad request.
 *       401:
 *         description: Authorization information is missing or invalid.
 *       404:
 *        description: A user with the specified ID was not found.
 *       5XX:
 *        description: Unexpected error.
 */
