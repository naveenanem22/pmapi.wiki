* https://restfulapi.net/resource-naming/
* https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#docs

1. Majority of the time we should use nouns as Resource names in the URL path. Try best to make an action(pay, process capture) into way of representing in Resource attribute.
2. If a list of requests can be grouped functionally, then prefix resource with group-name(eg: cart-management, project-management):
Eg: _http://localhost:8080/v0/task-management/tasks_
3. Do not use underscores in the path..and try to use hyphen(-) instead
4. All field names in JSON must be camelCase.
