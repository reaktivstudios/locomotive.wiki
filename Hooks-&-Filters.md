## Actions

* `_rkv_batch_{$batch_process_slug}`
    * PARAMETERS: 
        * `$step`: The current step that the batch is on. 
    * INFO:
        * This is the action that the entire plugin revolves around. When you tell a batch to run, it calls this hook and sends the current step of the process (1 if it's the initial run) and that tells the plugin to run whatever callback you registered for that batch.

* `_rkv_batch_{$batch_process_slug}_reset`
    * PARAMETERS: 
        * None.
    * INFO:
        * This is the action that gets run when you reset a batch process.

## Filters

We don't currently implement any filters.