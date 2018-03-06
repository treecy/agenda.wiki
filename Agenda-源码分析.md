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

//e.g. definitions={A:[], B:[]}
for (jobName in definitions) {
  if ({}.hasOwnProperty.call(definitions, jobName)) {
    jobQueueFilling(jobName);
  }
}
```
2 [#jobQueueFilling()](https://github.com/treecy/agenda/blob/master/lib/utils/process-jobs.js#L188)
```javascript
self._nextScanAt = new Date(now.valueOf() + self._processEvery); //下一个轮询的timestamp

/* 查找复合以下条件的一个 job, 并且设置 lockedAt=now
*  {
      $or: [{
        name: jobName,
        lockedAt: null,
        nextRunAt: {$lte: this._nextScanAt},
        disabled: {$ne: true}
      }, {
        name: jobName,
        lockedAt: {$exists: false},
        nextRunAt: {$lte: this._nextScanAt},
        disabled: {$ne: true}
      }, {
        name: jobName,
        lockedAt: {$lte: lockDeadline},
        disabled: {$ne: true}
      }]
    }
*/
self._findAndLockNextJob(name, definitions[name], (err, job) => {
    // Still have the job?
    if (job) {
        self._lockedJobs.push(job); // 1. Add it to lock list
        definitions[job.attrs.name].locked++; // 2. Add count of locked jobs
        enqueueJobs(job); // 3. 根据优先级， 插入到 jobQueue 中
        jobQueueFilling(name); // 4. 继续查找该jobname的下一个job
        jobProcessing(); // 运行jobQueue中的job
    }
});
```
> [agenda/find-and-lock-next-job](https://github.com/treecy/agenda/blob/master/lib/agenda/find-and-lock-next-job.js#L41)

3. [#jobProcessing()](https://github.com/treecy/agenda/blob/master/lib/utils/process-jobs.js#L226)
```javascript
// 从后往前， 从jobQueue找到一个满足条件的job的index
// const job = jobQueue.splice(next, 1)[0];
// const jobDefinition = definitions[job.attrs.name];
let next;
for (next = jobQueue.length - 1; next > 0; next -= 1) {
  const def = definitions[jobQueue[next].attrs.name];
  if (def.concurrency > def.running) {
    break;
  }
}

// 如果没有超过concurrency的最大值
if (jobDefinition.concurrency > jobDefinition.running && self._runningJobs.length < self._maxConcurrency) {
  // Get the deadline of when the job is not supposed to go past for locking
  const lockDeadline = new Date(Date.now() - jobDefinition.lockLifetime);

  // This means a job has "expired", as in it has not been "touched" within the lockoutTime
  // Remove from local lock queue
  if (job.attrs.lockedAt < lockDeadline) {
    self._lockedJobs.splice(self._lockedJobs.indexOf(job), 1);
    jobDefinition.locked--;
    jobProcessing();
    return;
  }

  // Add to local "running" queue
  self._runningJobs.push(job);
  jobDefinition.running++;

  // CALL THE ACTUAL METHOD TO PROCESS THE JOB!!!
  job.run(processJobResult);

  // Re-run the loop to check for more jobs to process (locally)
  jobProcessing();
} else {
  // Run the job immediately by putting it on the top of the queue
  enqueueJobs(job, true);
}

```

