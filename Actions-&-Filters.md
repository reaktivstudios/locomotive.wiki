## Actions

* `add_batch_processes`
    * PARAMETERS: 
        * None.
    * INFO:
        * The plugin relies on this action to load in the batches that you registered.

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

* `_rkv_batch_{$batch_process_slug}_update_result_status`
    * PARAMETERS: 
        * `$result`: The result which is getting a status update.
        * `$status`: The status that is getting set on that result.
    * INFO:
        * This action gets run when a status for a result is about to get set.

* `_rkv_batch_{$batch_process_slug}_get_result_status`
    * PARAMETERS: 
        * `$result`: The result which the status is being retrieved for.
    * INFO:
        * This action gets run when a status for a result is being retrieved.

## Filters

We don't currently implement any filters.