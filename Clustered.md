An appender for clustered environments with support for multiple appenders.

    if (cluster.isMaster) {

        // Init master logger
        log4js.configure({
            appenders: [
                { 
                    // Adding only one, "clustered" appender. 
                    type: "clustered",

                    // Add as many "normal" appenders as you like. 
                    // They will all be used once the "clustered" master appender receives a loggingEvent
                    appenders: [
                        { type: 'console' },
                        { type: 'file', filename: "log.log", maxLogSize: 10000000, backups: 10 },
                    ]
                }
            ]
        });

        // Init logger like you used to
        var logger = log4js.getLogger("master");

        // Fork workers.
        for (var i = 0; i < 4; i++) {
            var worker = cluster.fork();
            logger.info("forked: " + i);
        }

    } else {

        // Init worker loggers, adding only the clustered appender here.
        log4js.configure({
            appenders: [
                {type: "clustered"}
            ]
        });


        // Init logger like you used to
        var logger = log4js.getLogger("worker_" + cluster.worker.id);

        logger.info('message: ' + i + ' from worker ' + cluster.worker.id);

    }