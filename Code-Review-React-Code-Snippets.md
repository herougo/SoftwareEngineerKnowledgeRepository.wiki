### 1: Wrappers Around Logic Involving Redux Dispatch

```Javascript
import { useDispatch } from 'react-redux';
import { useNavigate } from 'react-router-dom';
import { logout } from './userSlice';
import { axiosLogout } from './userService';
import { useCallback } from 'react';

const useLogoutFlow = () => {
  const dispatch = useDispatch();
  const navigate = useNavigate();

  const logoutHandler = useCallback(async () => {
    try {
      await axiosLogout();
      dispatch(logout());
      navigate('/');
    } catch (error) {
      console.error('Logout failed:', error);
      // Optional: show a notification or retry
    }
  }, [dispatch, navigate]);

  return logoutHandler;
};
```

Why list dispatch and navigate as dependencies?

- dispatch: not really needed, but good for lint
    - source: https://stackoverflow.com/questions/56795607/what-are-the-cases-where-redux-dispatch-could-change
- navigation: The useNavigate() hook depends on useLocation().pathname + (a few other things).
    - source: https://stackoverflow.com/questions/73721043/react-router-usenavigate-with-a-useeffect-hook-proper-way-to-use