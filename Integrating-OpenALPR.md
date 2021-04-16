Integrating the OpenALPR Library
--------------------------------

# Deprecation Notice:

Per John Robling (Channel Business Manager at Rektor Systems) API integration is not a supported feature, and it is impossible to purchase a license to do so.  

All packages and documentation referring to any API but the online one are worthless, since the system refuses to work without a license which is no longer sold.


### OpenALPR Agent

OpenALPR can also be configured as a "black box" that makes data available to other systems.  When configured in this mode, OpenALPR is installed as a Linux daemon, and is configured to monitor one or more MJPEG video streams.  It automatically processes the images and produces JSON data describing the license plates found in the images.  This data can either be pushed to another server (as an HTTP POST) or pulled from another server (via beanstalkd queue).

More information about the OpenALPR agent is available here: https://github.com/openalpr/openalpr/wiki/OpenALPR-Daemon-(alprd)
