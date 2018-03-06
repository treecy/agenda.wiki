### agenda/start.js
首先，启动一个 agenda的服务：  
```javascript
var agenda = new Agenda({db: {address: mongoConnectionString}});
agenda.start();
```
[agenda/start.js](https://github.com/treecy/agenda/blob/master/lib/agenda/start.js)

```javascript
const processJobs = utils.processJobs;
process.nextTick(processJobs.bind(this));
```

***
### utils/process-jobs.js
[utils/process-jobs.js](https://github.com/treecy/agenda/blob/master/lib/utils/process-jobs.js) 这里是最核心的代码， 管理所有job的进程  
1 基于 `jobname` 将job插入队列 [#go](https://github.com/treecy/agenda/blob/master/lib/utils/process-jobs.js#L22)
```javascript
const definitions = this._definitions;
const jobQueue = this._jobQueue; // 这个是 running job queue， 存的running job的instance

for (jobName in definitions) {
  if ({}.hasOwnProperty.call(definitions, jobName)) {
    debug('queuing up job to process: [%s]', jobName);
    jobQueueFilling(jobName);
  }
}
```
2 [#jobQueueFilling()](https://github.com/treecy/agenda/blob/master/lib/utils/process-jobs.js#L188)
```javascript
self._nextScanAt = new Date(now.valueOf() + self._processEvery); //下一个轮询的timestamp

// For this job name, find the next job to run and lock it!
self._findAndLockNextJob(name, definitions[name], (err, job) => {
    // Still have the job?
    if (job) {
        self._lockedJobs.push(job); // 1. Add it to lock list
        definitions[job.attrs.name].locked++; // 2. Add count of locked jobs
        enqueueJobs(job); // 3. Queue the job to actually be run now that it is locked
        jobQueueFilling(name); // 4. Recursively run this same method we are in to check for more available jobs of same type!
        jobProcessing();
    }
});