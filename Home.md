# Table of contents
1. [Getting Started](#getting-started)
   1. [Keycloak Environment](#keycloak-env)
   2. [Keycloak Role](#keycloak-role)
   3. [Keycloak Client](#keycloak-client)
2. [Keycloak Installation](#keycloak-installation)
   1. [Using Keycloak with Docker](#keycloak-docker)
   2. [Docker-compose image Keycloak](#keycloak-docker-compose)
   3. [Keycloak with Kubernetes](#keycloak-kubernetes)
3. [References](#ref)


## Getting Started <a name="getting-started"></a>
Keycloak adalah open source program yang memungkinkan kita men-setup secure single sign on provider (SSO). Menurut wikipedia: 
> Single sign-on (SSO) is a property of access control of multiple related, yet independent, software systems.

Yang artinya, dengan adanya SSO, user hanya cukup masuk ke satu aplikasi dan akan memiliki akses ke semua aplikasi yang menggunakan single sign on tersebut.


### Keycloak Environment <a name="keycloak-env"></a>
Keycloak memiliki space/environment yang digunakan untuk mengatur aplikasi/object yang disebut **realm**. By default, keycloak memiliki satu realm bawaan yang disebut dengan `Master realm`. Realm ini dibuat khusus untuk memanage Keycloak dan digunakan untuk membuat realm lainnya (`Other realms`). 

`Other realms` dibuat oleh admin di master realm. Setiap realm berisi `User `dan `Application `di dalamnya. `Application `dimiliki oleh `User `dari realm tersebut. Users adalah entity yang bisa log in ke sistem. User bisa memiliki attribut seperti  email, username, address, phone number, dan birth day. User juga bisa diassigned ke group membership dan memiliki roles yang diassign (user role mappings). Data user disimpan di database bawaan keycloak/external DB yang tersinkronisasi dengan keycloak.

Konsep realm di keycloak:
![Keycloak Realm](https://www.keycloak.org/docs/latest/getting_started/images/master_realm.png)

Cara membuat realm:


[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/1ZpUA36vGTTeLjAjG6f5LfehlmWJ-5r7L/view?usp=sharing "Video Example") 

Karena di awal tidak ada user di realm yang baru dibuat, maka kita perlu membuat user baru. Caranya yaitu:


[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/168RUr9T6vHyGjrH5w7Mku_le7vH15YUg/view?usp=sharing "Video Example") 

### Keycloak Role<a name="keycloak-role"></a>
Roles dalam keycloak berguna untuk mengidentifikasi tipe atau kategori user. `Admin`, `user`, `manager`, dan `employee` biasanya adalah tipe role yang biasanya digunakan dalam organisasi. Aplikasi biasanya meng-assign access dan permissions ke roles yang spesifik daripada langsung ke masing - masing user, supaya tidak sulit untuk dimanage.

Contoh cara membuat role untuk sebuah realm ditunjukkan pada video ini:

[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/1Ks3C07HIXXyxbfz1jcg_AfAbrCbR82DD/view?usp=sharing "Video Example") 

### Keycloak Client <a name="keycloak-client"></a>
Clients adalah entity yang bisa meminta autentikasi dari user. Client merepresentasikan web application atau web service yang membutuhkan keycloak untuk authenticate dan authorize.

Ada 3 jenis client berdasarkan Access Type

- confidential: for server-side clients that need to perform a browser login and require a client secret when they turn an access code into an access token, (see Access Token Request in the OAuth 2.0 spec for more details). This type should be used for server-side applications.

- public: for client-side clients that need to perform a browser login. With a client-side application there is no way to keep a secret safe. Instead it is very important to restrict access by configuring correct redirect URIs for the client.
bearer-only

- Bearer-only access type: means that the application only allows bearer token requests. If this is turned on, this application cannot participate in browser logins.


Contoh cara membuat client di keycloak ada di video ini:

[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/1AHzyY3HDYoHawDX3JCuUhaL4cO_vR4Yv/view?usp=sharing "Video Example") 

Supaya bisa menggunakan client yang dibuat pada aplikasi, klik pada tab "Installation", kemudian pilih format yang ingin digunakan, misalnya JSON (ditunjukkan di video). File installation itu kemudian didownload supaya bisa digunakan di aplikasi. Contoh konfigurasi installation:

```json
{
  "realm": "Test Realm",
  "auth-server-url": "http://localhost:8080/auth",
  "ssl-required": "external",
  "resource": "test-realm-client",
  "public-client": true,
  "confidential-port": 0
}
```

Client juga bisa memiliki role buatan yang diassign khusus untuk client tersebut. Contoh cara memapping role ke client ditunjukkan pada video berikut:

[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/1_ma0YP8bwTaK0UXnH5fwItbp3WX23BWv/view?usp=sharing "Video Example") 

#### Keycloak Client Adapter <a name="keycloak-client-adapter"></a>
Keycloak mendukung protokol OpenID Connect (extention untuk OAuth 2.0) dan SAML 2.0 untuk mengamankan aplikasi dan service yang menggunakan keycloak. Supaya protokol tersebut bisa digunakan, keycloak membutuhkan library/adapter yang disebut keycloak client adapter. Keycloak client adapter adalah library yang mempermudah pengamanan aplikasi dan service dengan keycloak. Library keycloak client adapter mendukung protokol OpenID Connect dan SAML, dan berbagai bahasa pemrograman (dapat dilihat [di sini](https://www.keycloak.org/docs/latest/securing_apps/#supported-platforms)).

## Keycloak on Docker <a name="keycloak-installation"></a>

### Using Keycloak with Docker <a name="keycloak-docker"></a>

Keycloak bisa digunakan dengan Docker. Image keycloak bisa didapatkan dengan syntax berikut `docker pull quay.io/keycloak/keycloak`. 

Keycloak kemudian bisa dijalankan di terminal dengan syntax berikut
`docker run -p 8080:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin quay.io/keycloak/keycloak:12.0.2`. Syntax ini akan mengexpose keycloak ke port 8080 dan membuat initial user `admin` dengan password `admin`.

Untuk membuka dashboard keycloak, maka kita membuka web http://localhost:8080/auth/admin dan login menggunakan initial user dan password yang telah dibuat sebelumnya

### Docker-compose image Keycloak <a name="keycloak-docker-compose"></a>
Penggunaan docker-compose juga bisa dimanfaatkan untuk menggunakan keycloak. Contoh konfigurasi docker-compose untuk keycloak seperti berikut:
```yml
version: '3'
services: 
  postgres:
    image: postgres:latest
    environment: 
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: password
    ports: 
      - 5435:5432

  keycloak:
    image: jboss/keycloak:7.0.0
    environment: 
      KEYCLOAK_USER: admin
      KEYCLOAK_PASSWORD: admin
      PROXY_ADDRESS_FORWARDING: "true"
      DB_VENDOR: POSTGRES
      DB_ADDR: postgres
      DB_PORT: 5435
      DB_DATABASE: keycloak
      DB_USER: keycloak
      DB_PASSWORD: password
    ports: 
      - 8080:8080
    depends_on:
      - postgres
```
Di file docker-compose, kita juga bisa menentukan database yang akan digunakan untuk storage keycloak. Beberapa image database yang disupport oleh docker yaitu:
- `h2` untuk database H2 bawaan Keycloak
- `postgres` untuk Postgres database,
- `mysql` untuk MySql database.
- `mariadb` untuk MariaDB database.
- `oracle` untuk Oracle database.
- `mssql` untuk Microsoft SQL Server database.

Contoh penggunaan docker-compose pada keycloak ditunjukkan pada video berikut:

[![Video Example](https://media.gettyimages.com/vectors/video-player-widescreen-icon-flat-vector-id1158691457?b=1&k=6&m=1158691457&s=170x170&h=uRAzfD6UBGpY7KOcKXY6GqDffpCVlBnvlB45pEl5ryA=)](https://drive.google.com/file/d/1SuuiNfMJ2M6gTZdvSTzGsbrxJhBemgF9/view?usp=sharing "Video Example") 


### Using keycloak with Kubernetes <a name="keycloak-kubernetes"></a>
Keycloak bisa dideploy dan dijalankan menggunakan kubernetes. Contoh skema diagram penerapan keycloak pada sebuah webapp menggunakan Kubernetes ditunjukkan pada gambar berikut:

![image](https://i.ibb.co/QNSK7tN/Kube-Keycloak.png)

Seperti yang telah dijelaskan di section sebelumnya, di keycloak terdapat entity bernama client yang bisa meminta fungsi autentikasi dari keycloak. Pada gambar berikut untuk menghubungkan aplikasi dengan keycloak, ada perantara yang disebut dengan client adapter. 
> Client adapters are plugins that you install into your application environment to be able to communicate and be secured by Keycloak. Keycloak has a number of adapters for different platforms that you can download.

Contoh konfigurasi file .yaml yang digunakan bisa dilihat di [repository keycloak](https://gitlab.playcourt.id/b2b-squad/devops/-/tree/master/Keycloak/my-app). Pada project ini, client adapter yang digunakan yaitu OAuth2-Proxy. Konfigurasi yang digunakan mengikuti dokumentasi [OAuth2-Proxy](https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/#keycloak-auth-provider). Konfigurasi OAuth2-Proxy yang dibuat sebagai berikut:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: oauth2-proxy-config
  namespace: default
data:
  oauth2-proxy.cfg: |+
    # https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/#keycloak-auth-provider
    # ------- Provider config -------
    provider="keycloak"
    provider_display_name="Keycloak"
# 192.168.100.6 adalah IP keycloak yang disetting dari ingress, formatnya http(s)://<keycloak host>/auth/realms/<your realm>/protocol/openid-connect/<endpoint>
    login_url="https://keycloak.192.168.100.6.nip.io:8443/auth/realms/Kubeapps/protocol/openid-connect/auth" #Authentication endpoint
    redeem_url="https://keycloak.192.168.100.6.nip.io:8443/auth/realms/Kubeapps/protocol/openid-connect/token" #Token redemption endpoint
    validate_url="https://keycloak.192.168.100.6.nip.io:8443/auth/realms/Kubeapps/protocol/openid-connect/userinfo" #	Access token validation endpoint
    ssl_insecure_skip_verify="true"
    # ------- Client config -------
    #	the OAuth Client ID (keycloak's client)
    client_id="kubernetes" 
    #the OAuth Client Secret
    client_secret="e2cde65c-b44b-4ebb-bbfd-b1167b6b7a6f" 
    # Generate cookie secret: python -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(16)).decode())'
    cookie_secret="OQINaROshtE9TcZkNAm5Zs2Pv3xaWytBmc5W7sPX7ws="
    cookie_secure="true"
    redirect_url="http://localhost:31000/oauth2/callback"
    # ------- Upstream config -------
    # [http://]<addr>:<port> or unix://<path> to listen on for HTTP clients
    http_address="0.0.0.0:31000"
    # the http url(s) of the upstream endpoint, file:// paths for static files or static://<status_code> for static response. Routing is based on the path
    upstreams="http://127.0.0.1:80/"
    # Proxy Config
    # keycloak_group="/app1grp"
    #user_id_claim="preferred_username"
    skip_auth_routes=["/health.*"]
    skip_provider_button="true"
    reverse_proxy="true"
    email_domains=["*"]
    cookie_domains=[".nip.io"]
    whitelist_domains=[".nip.io:*"]
```

Tahapan yang perlu dilakukan untuk menjalankan program dijelaskan lebih lengkap [di sini](https://docs.google.com/document/d/13_gRlIEp1WOmvfshvoplAySrKlIEqxR4ScA1rzMCApU/edit?usp=sharing). 

Secara umum, ada beberapa hal yang perlu diset/dicreate di Keycloak supaya basic app bisa berjalan:
1. Realm untuk environment aplikasi
2. Client di realm buatan, sebagai representasi dari aplikasi yang akan menggunakan keycloak. Client dihubungkan ke Keycloak menggunakan client adapter, bisa menggunakan client-secret (khusus client tipe confidential), atau menggunakan file konfigurasi client yang didownload di tab `Installation` di halaman setting client; tergantung dengan yang diminta oleh client adapter
3. User (agar bisa login ke realm dan menggunakan aplikasi)


## References  <a name="ref"></a>
- [Keycloak on Docker](https://www.keycloak.org/getting-started/getting-started-docker)
- [Keycloak Containers Example](https://github.com/keycloak/keycloak-containers/tree/master/docker-compose-examples)
- [South and North Security](https://socradar.io/east-west-and-north-south-traffic-why-is-it-security-important/)
- [Dokumentasi lengkap Keycloak](https://www.keycloak.org/documentation.html)
