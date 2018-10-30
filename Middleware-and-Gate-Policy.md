**in controller file**

`if ($this->auth->user()->can('users.update', $request))`

**or**

`if ($request->user()->can('users.update', $request))`


**laravel will automatically take care of passing the user into the gate Closure**

`if (Gate::denies('users.update', $request))`
