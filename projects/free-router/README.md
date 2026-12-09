# FreeRouter

FreeRouter is a local prototype for sending chat requests to AI models that have been explicitly approved in its configuration. It uses simple task rules to choose a model and can try another approved option when one is unavailable.

The service has request and output limits and starts with external calls locked until a model is approved. It currently supports an OpenAI-compatible chat endpoint; other client interfaces are still planned. "Free" in the name is a goal for model selection, not a guarantee that a provider cannot charge for usage.
