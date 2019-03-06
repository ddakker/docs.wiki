# 쿠버네티스 기본 셋팅
https://github.com/kubernetes-sigs/kubespray
Tag: v2.8.3

#### UI 대시보드 사용을 위한 인증 정보 추가
    cat > dashboard-adminuser.yaml <<EOF
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: admin-user
      namespace: kube-system
    EOF
    
    kubectl create -f dashboard-adminuser.yaml
--------------
    cat > dashboard-adminuser-role.yaml <<EOF
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      name: admin-user
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: ClusterRole
      name: cluster-admin
    subjects:
    - kind: ServiceAccount
      name: admin-user
      namespace: kube-system
    EOF 
    
    kubectl create -f dashboard-adminuser-role.yaml
    
#### 인증 Token 확인
    kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')

#### 대시보드 URL 확인
    kubecel cluster-info
    
    Kubernetes master is running at https://192.168.23.63:6443
    coredns is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/coredns:dns/proxy
    kubernetes-dashboard is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy
    KubeRegistry is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/registry:registry/proxy
    
#### Ingress Nginx Controller 설정
https://github.com/kubernetes/ingress

Tag: nginx-0.20.0

    kubectl create namespace ingress-nginx
----
    wget https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.20.0/deploy/mandatory.yaml
    kubectl create -f mandatory.yaml
    
    kubectl get pods -n ingress-nginx
    
    wget https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.20.0/deploy/provider/baremetal/service-nodeport.yaml
    kubectl create -f service-nodeport.yaml
    
    kubectl get svc -n ingress-nginx
-------

### 테스터 도구
    cat > pod-netTester.yaml <<EOF
    apiVersion: v1 
    kind: Pod 
    metadata: 
      name: net-tester-for-ingress 
    spec: 
      containers: 
      - image: drlee001/net-tester 
        imagePullPolicy: IfNotPresent 
        name: net-tester-container 
      restartPolicy: Never
    EOF

    kubectl create -f pod-netTester.yaml   

    kubectl exec -it net-tester-for-ingress -- curl http:test1-tomcat-service
    kubectl exec -it net-tester-for-ingress -- curl -H Host:test1.ddakker.com http://10.233.73.92/

### App 배포
    cat > deployment-test1-tomcat.yaml <<EOF
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: test1-tomcat-deployment
    spec:
      selector:
        matchLabels:
          app: test1-tomcat-app
      replicas: 1
      template:
        metadata:
          labels:
            app: test1-tomcat-app
        spec:
          containers:
          - name: tomcat
            image: tomcat:latest
            ports:
            - containerPort: 8080
    EOF
    
    kubectl create -f deployment-test1-tomcat.yaml
    
    
    cat > service-test1-tomcat.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: test1-tomcat-service
    spec:
      ports:
        - name: "http"
          port: 80
          protocol: TCP
          targetPort: 8080
      selector:
        app: test1-tomcat-app
    EOF
    
    kubectl create -f service-test1-tomcat.yaml
    
    
    cat > ingress-test1-tomcat.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: test1-tomcat-ingress
    spec:
      rules:
      - host: test1.ddakker.com
        http:
          paths:
          - backend:
              serviceName: test1-tomcat-service
              servicePort: 8080
            path: /
            
    EOF
    
    kubectl create -f ingress-test1-tomcat.yaml    
    
### 접속 NodePort 확인
    kubectl get svc --all-namespaces
> ingress-nginx   ingress-nginx          NodePort    10.233.37.119   <none>        80:30301/TCP,443:32637/TCP,18080:32000/TCP   15m

### 접속
http://test1.ddakker.com:30301/


### Private Docker Registry 설정
모든 Node 에 /data/dockerReg 디스크 마운트

    cat > pv-pvc-docker-registry.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: registry-pv
    spec:
      accessModes:
        - ReadWriteOnce
      capacity:
        storage: 10Gi
      hostPath:
        path: /data/dockerReg
    ---
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: registry-pvc
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
    EOF

    kubectl create -f pv-pvc-docker-registry.yaml

### Docker Daemon 설정
Master 및 모든 Node 에 동일하게

    vi /etc/docker/daemon.json
    {
      "insecure-registries": ["registry.kube-system.svc.cluster.local:5000"]
    }
    systemctl restart docker

### Private Docker Registry 로 배포
    cat > deployment-test-jbosseap71.yaml <<EOF
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: test-jbosseap71-deployment
    spec:
      selector:
        matchLabels:
          app: test-jbosseap71-app
      replicas: 1
      template:
        metadata:
          labels:
            app: test-jbosseap71-app
        spec:
          containers:
          - name: jbosseap71-khanapm
            image: registry.kube-system.svc.cluster.local:5000/openshift/jbosseap71-khanapm:5.1.0-4.2.test
            imagePullPolicy: Always
            env:
              - name: KHAN_HOST
                value: "192.168.23.230"
            ports:
            - containerPort: 8080
    EOF
    
    kubectl create -f deployment-test-jbosseap71.yaml

### Jenkins 설치

    ### Jenkins 설치

    cat > pv-pvc-jenkins.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: jenkins-pv
    spec:
      capacity:
        storage: 30Gi
      accessModes:
        - ReadWriteOnce
      hostPath:
        path: /data/jenkinsReg
        
    ---
        
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: jenkins-pvc
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
    EOF

    kubectl create -f pv-pvc-jenkins.yaml

    cat > deployment-jenkins.yaml <<EOF
    apiVersion: extensions/v1beta1 # for versions before 1.7.0 use apps/v1beta1
    kind: Deployment
    metadata:
      name: jenkins-deployment
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: jenkins
      template:
        metadata:
          labels:
            app: jenkins
        spec:
          containers:
          - name: jenkins
            image: jenkins:2.60.3
            ports:
            - containerPort: 8080
            volumeMounts:
              - mountPath: /var/jenkins_home
                name: jenkins-data-volume
          volumes:
            - name: jenkins-data-volume
              persistentVolumeClaim:
                claimName: jenkins-pvc
    EOF
        
    kubectl create -f deployment-jenkins.yaml

    cat > service-jenkins.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: jenkins
    spec:
      ports:
        - port: 8080
          targetPort: 8080
      selector:
        app: jenkins
    EOF
        
    kubectl create -f service-jenkins.yaml

    cat > ingress-jenkins.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: jenkins-ingress
    spec:
      rules:
      - host: jenkins.ddakker.com
        http:
          paths:
          - backend:
              serviceName: jenkins
              servicePort: 8080
            path: /
            
    EOF

    kubectl create -f ingress-jenkins.yaml 

### GIT 소스 배포
Jenkins + Gradle 을 활용하여 배포
Docker Build 가 가능한 Master 서버에 Dockerfile, build script 를 보내서 실행
1. Jenkins : Project Build Now
2. Gradle : WAR Clean Build
3. Gradle : Docker Build
4. Gradle : Private Registry Push(docker gradle plugin)
5. Kube Master : Kube Deployment Image Change

    http://bitbucket.dev.opennaru.com:7990/projects/TEST/repos/kube-source-deploy/browse

## 선택 사항  
### Nexus Docker Registry 설치
모든 Node 에 /data/nexusReg 디스크 마운트

    cat > pv-pvc-nexus.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: nexus-pv
    spec:
      capacity:
        storage: 30Gi
      accessModes:
        - ReadWriteOnce
      hostPath:
        path: /data/nexusReg
        
    ---
        
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: nexus-pvc
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 30Gi
    EOF
    
    kubectl create -f pv-pvc-nexus.yaml
      
    cat > deployment-nexus.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: nexus
    spec:
      replicas: 1
      template:
        metadata:
          labels:
            app: nexus
        spec:
          containers:
          - image: sonatype/nexus3
            imagePullPolicy: Always
            name: nexus
            ports:
            - containerPort: 8081
            - containerPort: 5000
            volumeMounts:
              - mountPath: /nexus-data
                name: nexus-data-volume
          volumes:
            - name: nexus-data-volume
              persistentVolumeClaim:
                claimName: nexus-pvc
    EOF
    
    kubectl create -f deployment-nexus.yaml

    cat > service-nexus.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: nexus-service
    spec:
      ports:
      - port: 80
        targetPort: 8081
        protocol: TCP
        name: http
      - port: 5000
        targetPort: 5000
        protocol: TCP
        name: docker 
      selector:
        app: nexus    
    EOF
    
    kubectl create -f service-nexus.yaml

    cat > ingress-nexus.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: nexus-ingress
    spec:
      rules:
      - host: nexus.ddakker.com
        http:
          paths:
          - backend:
              serviceName: nexus-service
              servicePort: 8081
            path: /
      - host: docker.ddakker.com
        http:
          paths:
          - backend:
              serviceName: nexus-service
              servicePort: 5000
            path: /
    EOF
    
    kubectl create -f ingress-nexus.yaml

##### 참고
> https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0
> https://akomljen.com/kubernetes-nginx-ingress-controller/
> https://bryan.wiki/288