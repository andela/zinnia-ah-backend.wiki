# Using Swagger API Documentation in your Project

#### THIS IS NOT A GUIDE ON HOW TO INSTALL OR CONFIGURE SWAGGER.

#### The syntex used in writing API documentation for this project.

To allow swagger-jsdoc to compile a comment the comment must follow the [jsdoc](http://usejsdoc.org) comment style and *@swagger* description should start the comment.
``` 
/**
* @swagger
*   api defination
*   continues on
*     and on
*/
```

the @swagger comment, should be followed by the API path `/api/v1/some/awesome/route`.
```
/**
* @swagger
* /api/v1/login
*/
```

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
