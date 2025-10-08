#### 1. Create a new pod called admin-pod with image busybox. Allow the pod to be able to set system_time. Container should sleep for 3200 seconds.

**Answer**:

 kubectl run admin-pod --image busybox sleep 3200 --dry-run=client -o yaml > pod.yml
 
  vi pod.yml

    apiVersion: v1
    kind: Pod
    metadata:
      creationTimestamp: null
      labels:
        run: admin-pod
      name: admin-pod
    spec:
      containers:
      - args:
        - sleep
        - "3200"
        image: busybox
        name: admin-pod
        securityContext:
          capabilities:
            add: ["SYS_TIME"]

#### 2. A kubeconfig file called test.kubeconfig has been created in /rrot/TEST. There is something went wrong with the configuration. Troubelshoot and fix.
**Answer**:
 * kubeconfig is a configuration file used by kubernetes command-line tool, kubectl to communicate with a kubernetes cluster.
 * We need to check the necessary information such as cluster endpoint, authentication details and context are correctly specified, need to check if the credentials are valid and upto date in the kubeconfig file.
        cd /TEST
        ls
        cat test.kubeconfig
        
 * We need to match API and need to check for server URL
 
        kubectl config view  ==> The port number here and .kubeconfig file should be same.
#### 3. Create a new deployment called web-proj-268 with image nginx:1.16 and 1 replica. Next upgrade the deployment to version 1.17 using rolling update. Make sure the version upgrade is recorded in the resource notation.
**Answer**:
* `Deployment` is a kubernetes object that manages a set of identical pods and ensure that the desired number of replicas is always running.
* `Annnotation` is a key-value pair that can be attached to Kubernetes resource to provide additional metadata.

       kubectl create deployment web-proj-268 --image nginx:1.16 

        controlplane:~$ kubectl get deploy
        NAME           READY   UP-TO-DATE   AVAILABLE   AGE
        web-proj-268   0/1     1            0           7s
        controlplane:~$ k describe deploy web-proj-268 
        Name:                   web-proj-268
        Namespace:              default
        CreationTimestamp:      Tue, 07 Oct 2025 21:53:30 +0000
        Labels:                 app=web-proj-268
        Annotations:            deployment.kubernetes.io/revision: 1
        Selector:               app=web-proj-268
        Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
        StrategyType:           RollingUpdate
        MinReadySeconds:        0
        RollingUpdateStrategy:  25% max unavailable, 25% max surge
        Pod Template:
          Labels:  app=web-proj-268
          Containers:
           nginx:
            Image:         nginx:1.16
            Port:          <none>
            Host Port:     <none>
            Environment:   <none>
            Mounts:        <none>
          Volumes:         <none>
          Node-Selectors:  <none>
          Tolerations:     <none>
        Conditions:
          Type           Status  Reason
          ----           ------  ------
          Available      True    MinimumReplicasAvailable
          Progressing    True    NewReplicaSetAvailable
        OldReplicaSets:  <none>
        NewReplicaSet:   web-proj-268-644bf88f4d (1/1 replicas created)
        Events:
          Type    Reason             Age   From                   Message
          ----    ------             ----  ----                   -------
          Normal  ScalingReplicaSet  20s   deployment-controller  Scaled up replica set web-proj-268-644bf88f4d from 0 to 1
        controlplane:~$  k get rs
        NAME                      DESIRED   CURRENT   READY   AGE
        web-proj-268-644bf88f4d   1         1         1       42s
        controlplane:~$ k get po 
        NAME                            READY   STATUS    RESTARTS   AGE
        web-proj-268-644bf88f4d-j2fpd   1/1     Running   0          51s
   
* Update image from nginx:1.16 to nginx:1.17 
  
      kubectl set image deployment <deployment_name> <container_name> <new_image>
            
      kubectl set image deployment web-proj-268 nginx=nginx:1.17 --record
            
      controlplane:~$ kubectl describe deploy web-proj-268 | grep -i image 
                              kubernetes.io/change-cause: kubectl set image deployment web-proj-268 nginx=nginx:1.17 --record=true
          Image:         nginx:1.17
      controlplane:~$ kubectl get pods
      NAME                            READY   STATUS    RESTARTS   AGE
      web-proj-268-6d994b5577-4g4h5   1/1     Running   0          5m3s
      controlplane:~$ kubectl get replicaset
      NAME                      DESIRED   CURRENT   READY   AGE
      web-proj-268-644bf88f4d   0         0         0       10m
      web-proj-268-6d994b5577   1         1         1       5m13s

      controlplane:~$ kubectl rollout history deployment web-proj-268 
      deployment.apps/web-proj-268 
      REVISION  CHANGE-CAUSE
      1         <none>
      2         kubectl set image deployment web-proj-268 nginx=nginx:1.17 --record=true
#### 4. Create a new deployment called web-003, scale the deployment to 3 replicas. Make sure the desired number of pods always running.
**Answer**:
* Control manager is responsible for managing the replicas, whenever the pods goes down is creates another pod.
* 
* 
        
