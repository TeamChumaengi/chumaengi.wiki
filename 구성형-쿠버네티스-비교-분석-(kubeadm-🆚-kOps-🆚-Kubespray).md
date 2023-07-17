<aside>
💡 **[[Control Plane & Data Plane](https://kubernetes.io/ko/docs/concepts/overview/components/)](https://kubernetes.io/ko/docs/concepts/overview/components/)**

- Control Plane (=Master node)
    - 쿠버네티스 클러스터를 제어하기 위한 노드
- Data Plane (=Worker Node)
    - 실제 어플리케이션이 구동되는 노
</aside>

# Overview

---

 **쿠버네티스 클러스터를 직접 구성하고 관리하는 것은 쉽지 않다. 구성 이후에도 증설, 업그레이드, 백업, 복구 등 지속해서 클러스터를 관리해야 하는 어려움이 있기 때문이다.**

따라서, **쿠버네티스 클러스터를 구성하고 관리하는 가장 간단한 방법은** 각 클라우드 서비스에서 제공하는 **관리형 쿠버네티스 도구를 이용하는 것**! 예를 들자면,,

- OCI의 Oracle Container Engine for Kubernetes (OKE)
- Azure의 Azure Kubernetes (AKS)
- AWS의 Amazon Elastic Kubernetes Service (EKS)
- GCP의 Google Kubernetes Engine (GKE)
    
    > 참고로, 쿠버네티스가 구글에서 만들어진만큼 쿠버네티스와 가장 잘 호환되는 클라우드 서비스는 GCP의 GKE
    > 

다만, **관리형 서비스를 이용**하게 되면, **비용적인 문제**도 있고 **커스터마이징에 제한이 있다는 한계**도 있습니다. 또한, **사내 서버 자원(온프레미스)에서는 클라우드 서비스의 관리형 쿠버네티스를 이용할 수도 없구여,,**,

- 하지만, 항상 구성형 쿠버네티스를 이용하는 것이 관리형 쿠버네티스를 이용하는 것보다 저렴하다고 말하기도 어려움!

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74e67142-483b-48ea-9c34-47131ede5995/Untitled.png)

## kubedam

---

- 쿠버네티스에서 공식 제공하는 클러스터 생성/관리 도구
    - 클러스터 생성을 위해 필요한 기초 생성, 관리 명령어들이 포함
    - 클러스터 생성/관리 도구이므로, 개별 node에 대한 container runtime, kubelet, CNI 등은 직접 설치해야 함.
- 여러 대 서버를 쿠버네티스 클러스터로 손쉽게 구성 가능
- 초기에는 HA(Hight Availability, 고가용성)를 갖춘 클러스터를 구성하기 어려워 테스트용 클러스터 구성에 주로 사용했지만, **최근에는 HA를 제공하는 클러스터까지 구성 가능**
    - **[[kubeadm HA topology](https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/ha-topology/)](https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/ha-topology/)**
        - **stacked(중첩된) etcd - etcd 클러스터를 마스터에 함께 설치해서 운용
        (kubedam의 기본 토폴로지)**
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/98b86fae-a448-4a94-86a2-596173360596/Untitled.png)
            
            - etcd에서 제공하는 분산 데이터 저장소 클러스터를 마스터 노드 구성 요소를 실행하는 kubeadm으로 관리되는 노드에 의해 형성된 클러스터 상단에 중첩하는 토폴로지
            - kube-apiserver는 로드밸런서를 이용하여 워커 노드에 노출되어 있음
            - 마스터 노드는 local etcd를 생성하고 이 etcd는 오직 해당 노드의 `kube-apiserver`와만 통신
                - 비슷한 방식으로 `kube-controller-manager`와 `kube-scheduler`에도 적용
            - **컨트롤 플레인과 etcd가 같은 노드에 묶여 있음.**
                - 장점
                    - external etcd 노드의 클러스터를 구성하는 것보다 단순, 복제 관리도 간단
                - 단점
                    - 커플링에 실패할 위험 有
                    - 한 노드가 다운되면, ectd와 컨트롤 플레인을 모두 잃고 중복성도 손상
                        - 더 많은 컨트롤 플레인 노드를 추가하여 위험도 낮출 수 있긴 함
                            - 따라서, 최소 3 개인 중첩된 마스터 노드를 운영해야
        - **external(외부) etcd - etcd 클러스터를 마스터 노드가 아닌 다른 곳에 구성해두고 사용**
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/716a3905-a932-457e-8588-27f6b4b0b627/Untitled.png)
            
            - **컨트롤 플레인(마스터 노드)과 etcd를 분리**
                - 장점
                    - 컨트롤 플레인 인스턴스나 etcd를 잃는 충격이 적음
                    - 클러스터 중복성에 있어 stacked HA topology만큼 영향을 미치지 X
                - 단점
                    - stacked etcd에 비해 호스트 개수가 두 배나 필요
                    - external etcd로 HA 클러스터를 구성하기 위해서는 최소 3 개의 컨트롤 플레인(마스터 노드)와 3 개의 etcd 노드가 필요
- 다음과 같은 경우에 유용
    - 쿠버네티스를 사용해 볼 수 있는 간단한 방법
    - (쿠버네티스) 기존 사용자가 클러스터 설정을 자동화하고 애플리케이션을 테스트하는 방법
    - 

## kOps

---

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b2321451-d35b-4aca-9af3-c1a24a87cafe/Untitled.png)

- 쿠버네티스 클러스터를 생성, 삭제, 업그레이드 및 유지 관리하는데 도움
- 필요한 클라우드 인프라 프로비저닝

- 주요 기능
    - 자동화된 인프라 생성 및 클러스터 배포/프로비저닝
    - 클라우드 공급자의 기본 기능 지원
    - 업데이트 및 업그레이드 지원

- 지원
    - AWS, GCP 공식 지원
    - DigitalOcean, Hetzner, Openstack 베타 지원
    - Azure 알파 지원

## [[Kubespray](https://github.com/kubernetes-sigs/kubespray)](https://github.com/kubernetes-sigs/kubespray)

---

- 특징
    - 서버 환경 설정 자동화 도구인 Ansible 기반으로 개발
        - 설정에 따라 사용자에게 맞는 다양한 형식으로 쿠버네티스 클러스터를 구성할 수 있으므로, 온프레미스 환경에서 사용 서비스의 쿠버네티스 클러스터를 구성할 때 유
- 요구 사항
    - 쿠버네티스의 최소 필수 버전은 1.25 (2023.07.26 기준) ⇒ [[쿠버네티스 버전 확인하기](https://kubernetes.io/releases/)](https://kubernetes.io/releases/)
    - `Ansible v2.11+`, `Jinja 2.11+`, `python-netaddr`이 Ansible 명령어를 실행할 머신에 설치되어 있어야 함.
    - 도커 이미지를 가져오기 위해서는 인터넷에 액세스 가능해야 하며, 그렇게 하고 싶지 않을 경우, 추가적인 환경 구성을 진행해야 함.
    - 대상 서버는 IPv4 전달을 허용하도록 구성
        - 포드 및 서비스에 IPv6을 사용하는 경우, 대상 서버는 IPv6 전달을 허용하도록 구성됨
    - 방화벽은 관리되지 않음
    - 루트가 아닌 사용자 계정에서 kubespray를 실행하는 경우, 대상 서버에서 올바른 권한을 갖고 명령어를 실행할 수 있도록 권한을 부여해야 함. 그 후, `ansible_become` 플래그 또는 명령 매개변수 `--become` 혹은 `-b`를 지정해야함.
- **Kubespray의 클러스터 고가용성(HA) 구조**
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7c6a8a11-8f3e-488e-838a-8f0141a19af2/Untitled.png)
    
    - Kubeadm처럼 별도의 로드밸런서를 사용하지 않고 노드 각각의 nginx가 리버스 프록시로 실행되며, 이 리버스 프록시가 전체 마스터 노드를 바라보는 구조
    - 쿠버네티스의 컴포넌트들은 직접 마스터 노드와 통신하지 않고 자신의 서버 안 nginx와 통신
    

# Compare

---

### Kubespray 🆚 kOps

- Kubespray는Ansible을 사용하여 베어메탈 및 대부분의 클라우드에서 실행
- kOps는 프로비저닝 오케스트레이션을 직접 수행하므로 배포 플랫폼에서 유연성이 떨어짐.

⇒ Ansible 배포에 익숙하거나 여러 플랫폼에서 쿠버네티스 클러스터를 실행하려는 사람은 Kubespray가 적절.

⇒ 지원하는 클라우드의 고유한 기능과 더 밀접하게 통합되어 있으므로, 하나의 플랫폼을 사용할 것이라는 것을 알고 있는 경우 kOps가 적절

# Conculsion

---

 OCI 혹은 Openstack 위에서 쿠버네티스 환경을 조성해야 하는 현 상황에서, 공식 지원을 하지 않는 kOps는 제외를 하였다.

Kubedam의 경우, 버전 관리가 까다롭다는 장점이 존재하지만, 쿠버네티스를 처음 시작하는 사람도 쉽게 쿠버네티스를 설치할 수 있다는 장점이 있으며, 베어메탈 혹은 ec2 인프라 환경에 관계 없이 일반적인 리눅스 서버라면 모두 사용할 수 있다는 장점이 존재한다. 

하지만 결론적으로, **내가 선택한 방법은 Kubespray**이다. kubedam은 쿠버네티스에서 가장 많이 사용하는 클러스터 프로비저닝 도구이면서, 쿠버네티스를 처음 시작하는 사람도 쉽게 쿠버네티스를 설치할 수 있다는 장점이 존재하지만,  HA를 고려한 아키텍처를 구성하기 위해, 여러 개의 컨트롤 플레인을 설정해야 하는 상황에서 **한 번의 설정으로 클러스터의 컨트롤 플레인 및 워커 노드를 구성할 수 있다는 장점이 크게 다가왔기 때문이다. 또한, Ansible을 통해 쿠버네티스의 노드들의 자동화할 수 있다는 장점도 크게 다가왔으며,  추가적으로, 다른 프로비저닝 도구에 비해 OS 설정부터 애드온 설치까지 더 넓은 범위의 자동화에서 자유롭기 때문이다.**