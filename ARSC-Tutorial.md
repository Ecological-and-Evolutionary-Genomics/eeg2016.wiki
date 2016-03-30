- login to pacman

        ssh user@pacman.arsc.edu
        cd $CENTER/ALL

- qstat: looks at jobs

        qstat

- make job in text editor

        nano <job name>

- to submit job, returns job number (keep track of job number, you may need it for other things)

        qsub <job name>

- to kill job

        qdel <job number>

- to submit Interactive job on 'bio'

        qsub -q bio -I

- more info here: http://www.arsc.edu/arsc/support/news/systemnews/index.xml?system=pacman

- Which Queues are available? See 'qstat -q' for a complete list of system queues

        Queue Name     Purpose of queue
        -------------  ------------------------------
        standard       General use routing queue, routes to standard_16 queue.
        standard_4     General use by all allocated users. Uses 4-core nodes.                    
        standard_12    General use by all allocated users. Uses 12-core nodes.
        standard_16    General use by all allocated users. Uses 16-core nodes.
        bigmem         Usable by all allocated users requiring large memory resources. Uses 32-core large memory nodes.
        debug          Quick turnaround queue for debugging work.  Uses 12-core and 16-core nodes.
        background     For projects with little or no remaining allocation. This queue has the lowest priority, however projects running jobs in this queue do not have allocation deducted. The number of running jobs or processors available to this queue may be altered based on system load. Uses 16-core nodes.         
        shared         Queue which allows more than one job to be placed on a node.  Jobs will be charged for the portion of the cores used by the job.  MPI, OpenMP and memory intensive serial work should consider using the standard queue instead.   Uses 4-core nodes.
        transfer       For data transfer to and from $ARCHIVE.  Be sure to bring all $ARCHIVE files online using batch_stage prior to the file copy.  





