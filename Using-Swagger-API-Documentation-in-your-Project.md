# Using Swagger API Documentation in your Project

#### THIS IS NOT A GUIDE ON HOW TO INSTALL OR CONFIGURE SWAGGER.

#### The syntex used in writing API documentation for this project.

| SYNTEX | DESCRIPTION |
| ------ | ----------- |
| @swagger | start tag, must place before defination of any api comment |
| $ref: '#/defination/{group}'| used to reference api defination group |
| parameters: | specify the parameters that an api should use. |
|  - name:  {inputName} | specify the name an input parameter. |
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

To allow swagger-jsdoc to compile a comment the comment must follow the [jsdoc](http://usejsdoc.org) comment style and *@swagger* description should start the comment.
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
HOW TO USE
```
### Important tags/properties

***
| property | description | how_to_use |
| -------- | ----------- | --- |
| method | this should be replaced with the request method to be used e.g. **POST, GET, PATCH** | **post:** |
| tagDefination | this is the group in which the route falls under. eg. `/api/v1/users/login` would be written as `- users`, because it belongs to the users classification | **- users** |
***
```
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
