# Services

All the services are stored in the `services` directory. Each file in this directory is a service that profides some informations about the service, the authentication, the triggers and the actions. Here is an example of a service file:

**_template.js**
```js
import { Router } from 'express';
import axios from 'axios';

export const id = '';
export const name = '';
export const description = '';
export const color = '#000000';
export const icon = '/serviceIcon.png';

export const connect = async (userId) => {
    try {
        return { status: "success", url: ``, auth: true };
    } catch (error) {
        return { status: "error", msg: error };
    }
};

export const callback = async (code) => {
    try {
        return { status: "success", action: ``, token: `` };
    } catch (error) {
        return { status: "error", msg: error };
    }
};

export const triggers = [
    {
        id: 1,
        name: '',
        description: '',
        fields: [
            {
                id: '',
                name: '',
                description: '',
                type: 'text'
            }
        ],
        check: async (autoId, userData, params, checkData, token) => {
            return null;
        }
    }
];

export const reactions = [
    {
        id: 1,
        name: '',
        description: '',
        fields: [
            {
                id: '',
                name: '',
                description: '',
                type: 'text'
            }
        ],
        execute: async (userData, params, token, triggerData) => {
        }
    }
];

export const router = Router();
```

This file is the template of a service file. You can find it in the `services` directory and you can use it to create a new service. You just need to fill the informations about the service, the authentication, the triggers and the actions.

### Service informations

// TODO
