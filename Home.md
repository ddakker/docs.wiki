# 쿠버네티스 기본 셋팅
https://github.com/kubernetes-sigs/kubespray
Tag: v2.8.3

## 저장소 설정
Node 가 2개 이상이라면 공유 저장소를 설치 한다.

### NFS 구성
관련 설치는 인터넷 참조
1. Master1 서버에 NFS 서버를 설치
    
#### Master1
    mkdir -p /NFS/data/jenkinsReg
    mkdir -p /NFS/data/dockerReg
    mkdir -p /NFS/data/prometheusAlertmanagerReg
    mkdir -p /NFS/data/prometheusServerReg
    mkdir -p /NFS/data/grafanaReg
    chmod -R 777 /NFS/data/

## 인증 정보 추가
UI 대시보드를 사용하기 위해서는 ```cluster-admin``` 이라는 Role을 할당해야 한다.

### UI 대시보드 사용을 위한 인증 정보 추가
    cat > dashboard-admin-userAndRole.yaml <<EOF
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: admin-user
      namespace: kube-system

    ---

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
    
    kubectl create -f dashboard-admin-userAndRole.yaml
    
### 인증 Token 확인
    kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')

### 대시보드 URL 확인
    kubecel cluster-info
    
    Kubernetes master is running at https://192.168.23.63:6443
    coredns is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/coredns:dns/proxy
    kubernetes-dashboard is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy
    KubeRegistry is running at https://192.168.23.63:6443/api/v1/namespaces/kube-system/services/registry:registry/proxy

#### 대시보드 접속
위에서 확인한 Token 값으로 로그인 한다.

## DNS 설정
### CoreDNS 에 외부 DNS 정보를 추가
CoreDNS 에 없는 정보에 대해서 찾을 수 있도록 외부 DNS를 등록한다.(168.126.63.2, 8.8.8.8 등)


    kubectl edit configmap coredns -n kube-system

            health
            kubernetes cluster.local in-addr.arpa ip6.arpa {
              pods insecure
              upstream 192.168.23.2 8.8.8.8
              fallthrough in-addr.arpa ip6.arpa
            }
            prometheus :9153
            proxy . 192.168.23.2
            cache 30
            loop
            reload
            loadbalance
        }
    kind: ConfigMap


## Docker Registry
### Private Docker Registry 설정
Addon 으로 이미 설치되어 있다.

    cat > pv-pvc-docker-registry.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: registry-pv
      namespace: kube-system
    spec:
      accessModes:
        - ReadWriteOnce
      capacity:
        storage: 10Gi
      nfs:
        server: 192.168.23.63
        path: /NFS/data/dockerReg
    ---
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: registry-pvc
      namespace: kube-system
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
    EOF

    kubectl create -f pv-pvc-docker-registry.yaml -n kube-system

## Ingress Nginx Controller 설치
사용자의 모든 요청은 Ingress Ngin Controller 를 통해서 각 Ingress 를 찾는다.

사용자가 애플리케이션까지 도달하기 위해서 아래와 같은 단계를 거친다.
1. 사용자 Browser
    * http://tomcat.kube.opennaru.com
2. 외부의 DNS 를 통해 내부 VIP IP 획득
3. 192.168.23.63(Kube master1 에 Harpxy VIP)
4. Ingress Nginx Controller
    * tomcat.kube.opennaru.com 에 맞는 Ingress 탐색
5. Ingress (tomcat-test)
    * Servie 와 맵핑
    * VirtualHost 설정과 같이 host 에 도메인을 설정한다.
6. Service
    * Pod 목록을 가지고 있다.(CodeDNS 이용)
7. Pod (Deploment)

### Ingress Nginx Controller 설정
https://github.com/kubernetes/ingress
Tag: nginx-0.20.0

    wget https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.20.0/deploy/mandatory.yaml
    kubectl create -f mandatory.yaml

    kubectl get pods -n ingress-nginx

정상적으로 Running 인지 확인

    NAME                                        READY   STATUS    RESTARTS   AGE
    default-http-backend-85b8b595f9-vqdcn       1/1     Running   0          48s
    nginx-ingress-controller-866568b999-qd7gg   1/1     Running   0          48s

    
    wget https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.20.0/deploy/provider/baremetal/service-nodeport.yaml

NodePort 추가(추가 하지 않을 경우 30000-32767 사이에서 랜덤하게 설정)
    kubectl create -f service-nodeport.yaml
    
    kubectl get svc -n ingress-nginx

30080, 30443 NodePort 확인

    NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
    default-http-backend   ClusterIP   10.233.53.151   <none>        80/TCP                       6m31s
    ingress-nginx          NodePort    10.233.13.64    <none>        80:30080/TCP,443:30443/TCP   38s

-------

## 애플리케이션 테스트
### 공개 Docker Registry 의 테스트 Tomcat 애플리케이션 배포
    cat > deployment-tomcat-test.yaml <<EOF
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: tomcat-test
    spec:
      selector:
        matchLabels:
          app: tomcat-test
      replicas: 1
      template:
        metadata:
          labels:
            app: tomcat-test
        spec:
          containers:
          - name: tomcat
            image: tomcat:latest
            ports:
            - containerPort: 8080
    EOF

    kubectl create -f deployment-tomcat-test.yaml

-----

    cat > service-tomcat-test.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: tomcat-test
    spec:
      ports:
        - name: "http"
          port: 80
          protocol: TCP
          targetPort: 8080
      selector:
        app: tomcat-test
    EOF

    kubectl create -f service-tomcat-test.yaml

-----

    cat > ingress-tomcat-test.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: tomcat-test
    spec:
      rules:
      - host: tomcat.kube.opennaru.com
        http:
          paths:
          - backend:
              serviceName: tomcat-test
              servicePort: 8080
            path: /
    EOF

    kubectl create -f ingress-tomcat-test.yaml  
    
#### Tomcat Pod, Service, Ingress 확인
    kubectl get pod,svc,ing

#### Tomcat 접속
http://tomcat.kube.opennaru.com:30080/


## Docker Registry 이용한 Docker 빌드 배포(사용자 Application 포함)
### Docker Daemon 설정
#### Private Registry 정보 확인
    kubectl describe svc registry -n kube-system

    Name:              registry
    Namespace:         kube-system
    Labels:            addonmanager.kubernetes.io/mode=Reconcile
                       k8s-app=registry
                       kubernetes.io/cluster-service=true
                       kubernetes.io/name=KubeRegistry
    Annotations:       kubectl.kubernetes.io/last-applied-configuration:
                         {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"addonmanager.kubernetes.io/mode":"Reconcile","k8s-app":"regist...
    Selector:          k8s-app=registry
    Type:              ClusterIP
    IP:                10.233.19.81
    Port:              registry  5000/TCP
    TargetPort:        5000/TCP
    Endpoints:         10.233.74.6:5000
    Session Affinity:  None
    Events:            <none>

#### Master 및 모든 Node 에 동일하게 설정
내부 DNS 를 통한 서비스 접근 패턴은 아래와 같다.

[service].[namespace].svc.cluster.local (cluster.local 은 설치시 지정한 이름이다)

    vi /etc/docker/daemon.json
    {
      "insecure-registries": ["registry.kube-system.svc.cluster.local:5000"]
    }
    systemctl restart docker

### Private Docker Registry 에 Push
KHAN APM JBoss EAP 7.1 버전으로 테스트

build.sh 파일 상단 URL 정보 수정 ```export REGISTRY_URL=registry.kube-system.svc.cluster.local:5000``` 로 변경

    cd /root/khan-ocp-images-5.1.0-4.1-20181218/jboss-eap71  
     ./build.sh

### Private Docker Registry 를 이용한 JBoss EAP 7.1 배포
    cat > deployment-test-jbosseap71.yaml <<EOF
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: jbosseap71-test
    spec:
      selector:
        matchLabels:
          app: jbosseap71-test
      replicas: 1
      template:
        metadata:
          labels:
            app: jbosseap71-test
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

-----

    cat > service-jbosseap71-test.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: jbosseap71-test
    spec:
      ports:
        - name: "http"
          port: 80
          protocol: TCP
          targetPort: 8080
      selector:
        app: jbosseap71-test
    EOF

    kubectl create -f service-jbosseap71-test.yaml

-----

    cat > ingress-jbosseap71-test.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: jbosseap71-test
    spec:
      rules:
      - host: jbosseap71.kube.opennaru.com
        http:
          paths:
          - backend:
              serviceName: jbosseap71-test
              servicePort: 8080
            path: /
    EOF

    kubectl create -f ingress-jbosseap71-test.yaml  

#### JBoss EAP 7.1 접속 확인
http://jbosseap71.kube.opennaru.com:30080/

인스턴스가 KHAN APM 에도 붙는지 확인한다.

## 배포 자동화
Docker Build, Push, Kubernetes Deployment 의 image 정보를 변경하여 애플리케이션을 자동 배포
### Jenkins 설치
    cat > pv-pvc-jenkins.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: jenkins-pv
      namespace: kube-public
    spec:
      capacity:
        storage: 30Gi
      accessModes:
        - ReadWriteOnce
      nfs:
        server: 192.168.23.63
        path: /NFS/data/jenkinsReg
        
    ---
        
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: jenkins-pvc
      namespace: kube-public
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
    EOF

    kubectl create -f pv-pvc-jenkins.yaml

-----

    cat > deployment-jenkins.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: jenkins
      namespace: kube-public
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
            image: jenkins/jenkins:2.150.3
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

-----

    cat > service-jenkins.yaml <<EOF
    apiVersion: v1
    kind: Service
    metadata:
      name: jenkins
      namespace: kube-public
    spec:
      ports:
        - port: 8080
          targetPort: 8080
      selector:
        app: jenkins
    EOF
        
    kubectl create -f service-jenkins.yaml

-----

    cat > ingress-jenkins.yaml <<EOF
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
      name: jenkins
      namespace: kube-public
    spec:
      rules:
      - host: jenkins.kube.opennaru.com
        http:
          paths:
          - backend:
              serviceName: jenkins
              servicePort: 8080
            path: /
            
    EOF

    kubectl create -f ingress-jenkins.yaml 

#### Pod 로그에 나오는 초기 비밀번호 확인
파드(Pod) 메뉴 -> Pod -> 로그 클릭으로 확인

    Jenkins initial setup is required. An admin user has been created and a password generated.
    Please use the following password to proceed to installation:
    93f3096f85f8423985d289824bfed2d0

#### 접속
http://jenkins.kube.opennaru.com:30080/

#### 배포 절차
Jenkins + Gradle 을 활용하여 배포
1. Jenkins : Project Build Now
2. Gradle : WAR Clean Build
3. Gradle : Docker Build
4. Gradle : Private Registry Push(docker gradle plugin)
5. Kube Master : Kube Deployment Image Change

    http://bitbucket.dev.opennaru.com:7990/projects/TEST/repos/kube-source-deploy

#### Jenkins 설정
1. 새로운 Item
2. 이름 지정 후 Freestyle project 선택 후 생성
3. git 선택 후 git 주소 입력
4. 계정 정보 선택
    * Credentials > System > Global credentials (unrestricted) > Add Credentials 클릭으로 생성(Username/Password)
5. Add build step > Invoke gradle script 선택하여 추가
    * Jenkins 관리 > Global Tool Configuration > Gradle 추가 후 버전 설정
    * 관리에서 설정한 Gradle 버전 선택
    * Tasks > "clean build docker remoteImageDeploy" 입력
    * 고급 > Project properties > "buildNumber=${BUILD_NUMBER}" 입력

## 모니터링

### prometheus
#### PersistentVolume 추가

    cat > pv-pvc-prometheus.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: prometheus-alertmanager-pv
      namespace: kube-public
    spec:
      capacity:
        storage: 20Gi
      accessModes:
        - ReadWriteOnce
      nfs:
        server: 192.168.23.63
        path: /NFS/data/prometheusAlertmanagerReg
    ---
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: prometheus-server-pv
      namespace: kube-public
    spec:
      capacity:
        storage: 20Gi
      accessModes:
        - ReadWriteOnce
      nfs:
        server: 192.168.23.63
        path: /NFS/data/prometheusServerReg
    EOF
    
    kubectl create -f pv-pvc-prometheus.yaml

#### Helm 을 이용하여 설치

    git clone https://github.com/helm/charts.git
    cd charts
    helm install --name=prometheus stable/prometheus --set=server.ingress.enabled=True,server.ingress.hosts={prometheus.kube.opennaru.com} --namespace kube-public --set rbac.create=true
    
NAS 이슈로 설치 된 후 Deployment > prometheus-server 에서 아래 부분을 제거한 후 POD 를 삭제 하여 새롭게 시작되도록 한다.

    kubectl edit deployments.apps prometheus-server -n kube-public

    "initContainers": [
    ..
    "command": [
      "chown",
      "-R",
      "65534:65534",
      "/data"
    ],

#### 접속
http://prometheus.kube.opennaru.com:30080/

### Grafana 설치(Helm)

#### PersistentVolume 추가

    cat > pv-grafana.yaml <<EOF
    kind: PersistentVolume
    apiVersion: v1
    metadata:
      name: grafana-pv
      namespace: kube-public
    spec:
      capacity:
        storage: 10Gi
      accessModes:
        - ReadWriteOnce
      nfs:
        server: 192.168.23.63
        path: /NFS/data/grafanaReg
    EOF

    kubectl create -f pv-grafana.yaml

#### helm 을 이용하여 설치
위 prometheus 설치 했던 경로에서 진행

    helm install --name grafana stable/grafana --set=ingress.enabled=True,ingress.hosts={grafana.kube.opennaru.com},persistence.enabled=True --namespace kube-public --set rbac.create=true

NAS 이슈로 Deployment 에서 "command" 부분 제거

    kubectl edit deployments.apps grafana -n kube-public

    "initContainers": [
              {
                "name": "init-chown-data",
                "image": "busybox:1.30.0",
                "command": [
                  "chown",
                  "-R",
                  "472:472",
                  "/var/lib/grafana"
                ],

#### 접속
설치 이후 Password 접속 정보를 확인하는 명령어 출력

    kubectl get secret --namespace kube-public grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
    
http://grafana.kube.opennaru.com:30080/
admin/[위에서 출력된 값]

#### Grafana 와 Prometheus 연동
로그인 후 설정화면에서 Datasource 및 대시보드를 설정 한다.

1. Datasource 추가 
    * 왼쪽 셋팅 버튼 > Data Source
    * URL 부분에 http://prometheus-server 를 입력한다.
    * Prometheus 와 다른 namespace 에 설치 했다면 http://prometheus-server.[namespace명].svc.cluster.local
2. 대시보드 추가
    * 왼쪽 + 버튼 > Import 클릭
    * "Grafana.com Dashboard" 부분에 쿠버네티스 플러그인 아이디인 "8588" 를 입력
        * 이외 https://grafana.com/dashboards?search=kubernetes 에서 선택
    * "Prometheus" 부분에 앞서 설정한 Datasource 이름을 선택 

## 선택 사항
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

