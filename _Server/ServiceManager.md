The service manager is a class that manages all the services. It loads the services then manages the authentication, the triggers and actions of the services.

> **Note:** there is only one instance of the service manager in the whole server.

> If you want to know more about the services, you can check the [[ services | ServiceTemplate ]] page.

## Constructor

The service manager first loads the api routes of the services and automations. Then it loads all the files in the `services` directory and stores all the infos in an array. Finally, it starts the interval that checks the triggers every 10 seconds.

```js
constructor(app) {
    this.app = app;

    this.app.use('/service', servicesRouter);
    this.app.use('/automations', automationsRouter);

    this.services = [];
    this.serviceObject = [];
    this.importServices();

    this.intervalId = setInterval(() => this.checkTriggers(), 10000);
}
```

## Getters

The service manager has some getters to retrieve the services, the triggers and the actions.

```js
// returns all the services stored in the class
getServices();
// returns all the services stored in the class translated in the given language
getServicesTranslated(lang);
// returns the service with the given id
getService(id);
// returns the service with the given id translated in the given language
getServiceTranslated(lang, id);
// returns the trigger with the given service id and trigger id
getTrigger(serviceId, id);
// returns the reaction with the given service id and action id
getReaction(serviceId, id);
```

These getters are used by the api routes and other functions in the whole server.

## Interval function

The interval function checks all the triggers of all the automations activated by every users. If a trigger is triggered, it executes the reaction associated.

Here is an explanation of how it works:

- Get all the users in the database.
- For each user:
    - Get all the automations activated by the user.
    - For each automation:
        - Get the trigger of the automation.
        - Get the service's authentication of the trigger.
        - Check if the trigger is triggered -> See the [[ check function | ServiceTemplate#check-function ]]
        - If the trigger is triggered:
            - Get the reaction of the automation.
            - Get the service's authentication of the reaction.
            - Execute the reaction -> See the [[ execute function | ServiceTemplate#execute-function ]]

This function is called every 10 seconds.
