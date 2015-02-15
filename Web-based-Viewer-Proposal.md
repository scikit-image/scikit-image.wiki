Proposal
--------
- Use Matplotlib as the figure and the webagg backend as inspiration.
- Use New Matplotlib-based [canvas widgets](https://gist.github.com/blink1073/6e1c46bc77a7a201a4ae).
- Use Tornado and Websockets - modeled after [webagg](https://github.com/matplotlib/matplotlib/blob/master/lib/matplotlib/backends/backend_webagg.py).
- Use [jquery.dform](https://github.com/daffl/jquery.dform) (MIT License) to create the form as described [here](https://github.com/matplotlib/matplotlib/issues/4011#issuecomment-70511516).

Enhancements
------------
- Use `onchange` and `oninput` jQuery events to add interactivity.
- Add IPython support using `nbagg` as example. 

Open Questions
--------------
- Should the viewer use an MVC framework? - yes, Tornado - see [matplotlib](https://github.com/matplotlib/matplotlib/blob/master/lib/matplotlib/backends/backend_webagg.py#L120)
- Library for "standard" widgets? For example, [jQuery UI](http://jqueryui.com/demos/)? - jquery.dform uses jQuery UI, but allows you to specify the form using JSON, which means we can dynamically create the content from Python.