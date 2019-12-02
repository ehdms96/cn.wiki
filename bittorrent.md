# CN_bittorrent

# 디자인

### 명세

<img width="386" alt="디자인" src="https://user-images.githubusercontent.com/53773223/69931415-7da45780-150a-11ea-9c7a-9f9bd71c19c9.png">

- 그림과 달리 이번과제에서는 tracker가 따로 존재하지 않는다. 주어진 configuration.txt 파일을 통해 시작과 동시에 정보는 알 수 있다
- 5명의 피어가 있다 (1명의 seeder + 4명의 leeches)
- 청크는 10KB로 나뉘어져 있고 최대 3개의 청크가 업로드와 다운로드 스레드 사이에서 오고간다
- 모든 피어들이 모든파일의 청크를 받아 시더가 될 때까지 청크의 교환이 반복된다
- 피어들간의 소통은 콘솔에서 로그메세지로 확인할 수 있어야한다

### 추가구현

- 3개의 친구관계를 유지한다 ⇒ 다운로드 쓰레드를 친구의 수만큼(3개) 만든다

    [Torrent.java](http://torrent.java) / main함수
~~~java
        /* 친구의 숫자만큼 DownloadNeighborThread를 만든다 */
        for (int i = 1 ; i <= MAX_FRIENDS_NUM; i++) {
        	DownloadNeighborThread downloader = new DownloadNeighborThread(i);
        	Thread downloadThread = new Thread(downloader);
        	downloadThread.start();
        }
~~~
- 다운로드가 이루어지지 않으면 친구관계를 끊고 다른 친구를 찾아 친구요청을 한다 ⇒ 이미 친구인 관계를 제외하고 새로운 친구에 한하여 친구요청을 한다
~~~java
        /* 이미 연결이 되어있지 않으면, 즉 친구관계를 맺고 있는 피어가 아닌경우. */
        if (!alreadyConnected) {
        	/* 친구목록에 추가하기 위해서 인덱스를 받아옴 */
        	int friendArrIndex = getFriendArrIndex();
        	Torrent.friendsArr[friendArrIndex] = peerIndex;
        	/* 5초간 타임아웃일 경우, 청크맵을 재전송하고, 10초간 연결이 없는경우 연결을 해제한다 */
        	boolean isTimeOut = false;
        		/* 청크 다운로드 과정 수행 메인 로직.
        		* 1. INFORMATION 요청
        		* 2-1 만약 해당 피어가 파일 정보가 있고, 청크를 가지고 있는 경우
        		* 		3. 전달받은 정보를 바탕으로 미싱청크 찾기
        		* 		4-1. 만약 내 청크맵이 가득차지 않은 경우
        		* 			5. 랜덤 MissingChunkIndex를 전송함 (최대 3개)
        		* 			6. 해당 인덱스에 해당하는 청크 데이터를 전송받음 (최대 3개)
        		* 			 -> 1로 돌아감.
        		* 		4-2. 만약 내 청크맵이 가득찬 경우 (다운받을 필요 없음)
        		*			5. 연결 종료. 
        		* 2-2 만약 해당 피어가 파일 정보가 없는 경우
        		*  	3. 연결 종료. */
        		while (true) {
        			try {
        				Thread.sleep(Torrent.SLEEP_TIME);
        				sendUTF("INFORMATION");
        				receiveInformation(peerIndex);
        
        				if (Torrent.friendsStatus[peerIndex].equals("CHUNK")) {
        					System.out.println("<DownloadNeighborThread> server have chunk. download start");
        					findMissingChunkByRandom(peerIndex);
        					sendChunkMap();
        						if (chunkFull(Torrent.thisChunkMap)) {
        							System.out.println("<DownloadNeighborThread> chunk is full.");
        							break;
        						}
        
        						sendMissingChunkIndex();
        						receiveChunkData();
        						/* 요청을 받은경우, timeout 초기화 */
        						isTimeOut = false;
        						} 
        						else if (Torrent.friendsStatus[peerIndex].equals("NOCHUNK")) {
        							break;
        						}
        			} 
        			catch (SocketTimeoutException e) {
        				/* 10초간 응답이 없는경우 -> 해당 피어와 연결 종료, 다른 피어찾기. */
        				if (isTimeOut == true) {
        					System.out.println("<DownloadNeighborThread> timeout. find other connection");
        					break;
        				}
        				/* 5초간 응답이 없는경우, Timeout이 true가 됨. */
        				isTimeOut = true;
        				System.out.println("<DownloadNeighborThread> timeout. resend bitmap");
        			} 
        			catch (IOException e) {
        				e.printStackTrace();
        				System.out.println("<DownloadNeighborThread> error.");
        			}
        		}
        		/* 해당 인덱스와 친구연결 해제*/
        		Torrent.friendsArr[friendArrIndex] = -1;
        					
        		inputStream.close();
        		outputStream.close();
        		input.close();
        		output.close();
        }
~~~

# 실행과정

## 시더 설정

<img width="1228" alt="peer1_config_file" src="https://user-images.githubusercontent.com/53773223/69931384-6b2a1e00-150a-11ea-8dd8-c1330b4953eb.png">

peer1 : seeder

- File 폴더 안에 다른 peer가 원하는 파일을 갖고있다
- configuration.txt파일을 통해 자기자신의 IP와 port넘버를 알수있다 (첫번째줄이 자기자신, 두번째줄~다섯번째줄은 다른 친구)

## 각 peer의 config file 설정

<img width="1680" alt="peer_config_different" src="https://user-images.githubusercontent.com/53773223/69931387-6bc2b480-150a-11ea-98fe-e5fb4d57fc91.png">

peer2 ~ peer5

- 각각의 peerN에 맞게 자신의 정보를 첫번째줄로 바꾼다
- configuration파일의 첫번째 줄 IP주소와 port넘버가 자기 자신이다
1. peer1~peer5모두 2-3과정을 실행한다
2. javac [Torrent.java](http://torrent.java)
    - class파일을 만든다
3. java -Xmx1g Torrent test.pdf 
    - 메모리의 크기 설정, 클래스파일 이름, 자신이 받고자하는 file의 이름을 main의 argument로 넣는다

## peer들이 파일을 받기 전

<img width="1680" alt="peer_file받기전" src="https://user-images.githubusercontent.com/53773223/69931385-6b2a1e00-150a-11ea-92f5-5c6dd8fe8e77.png">

- peer2~peer5의 File파일에 받고자하는 test.pdf가 없는상태다

## Torrent실행(.gif)

![success](https://user-images.githubusercontent.com/53773223/69931410-79783a00-150a-11ea-8e4d-54cf1b526172.gif)

- peer2~peer5의 File폴더에 시더인 peer1으로부터 받은 test.pdf파일이 다운로드 된 것을 확인할 수 있다
- 파일을 다 받은 후 정상 종료함을 볼 수 있다

## peer들이 파일을 받은 후

<img width="1679" alt="peer_file받은후" src="https://user-images.githubusercontent.com/53773223/69931381-6a918780-150a-11ea-88c1-8183cce5e1c4.png">

- peer1에서 받은 파일과 같은 용량의 파일이 peer2에도 있다

    <img width="1157" alt="peer1_peer2" src="https://user-images.githubusercontent.com/53773223/69931399-6feed200-150a-11ea-8f89-44354db599a7.png">

- 마찬가지로 peer3에서도 확인할 수 있다

    <img width="1158" alt="peer1_peer3" src="https://user-images.githubusercontent.com/53773223/69931398-6feed200-150a-11ea-8c68-f3f3e492f486.png">

- peer4

    <img width="1157" alt="peer1_peer4" src="https://user-images.githubusercontent.com/53773223/69931397-6feed200-150a-11ea-86cc-c70b9f6a67d3.png">

- peer5

    <img width="1157" alt="peer1_peer5" src="https://user-images.githubusercontent.com/53773223/69931396-6f563b80-150a-11ea-9289-4ddb87d097f2.png">

# 소스코드

## Torrent.java

### 공유되는 멤버변수
~~~java
    final static int MAX_PEER_NUM = 5; /* 프로토콜 내의 최대 PEER수 */
    final static int MAX_FRIENDS_NUM = 3; /* 한 피어가 유지할 수 있는 최대 친구의 */
    final static int MAX_SEND_CHUNK_NUM = 3; /* 한번의 전송당 전송할 수 있는 최대 chunk수*/
    final static int DOWNLOAD_RESPONSE_TIMEOUT = 5000; /* 다운로드 하는 Thread의 Timeout=5초*/
    final static int SOCKET_CONNECT_TIMEOUT = 5000; /* 소켓 연결 요청의 Timeout=5초 */
    final static int SERVER_CONNECTION_TIMEOUT = 30000; /* 서버에 재시작 시간 Timeout=30초 */
    final static int SLEEP_TIME = 3000; /* 결과값 출력을 위한 SLEEP TIME */
    final static String CONFIG_FILENAME = "configuration.txt"; /* 네트워크에 연결된 피어들의 정보를 담고있음. */
    final static String FILE_DIR_NAME = "File"; /* 전송할 파일이 들어있는 디렉토리 이름 */
    final static int CHUNK_SIZE = 1024 * 10; /* 전송에 사용할 청크의 크기 */
    
    static String[] peerAddressArr = new String[MAX_PEER_NUM]; /* config file에서 읽어온 피어들의 url */
    static int[] peerPortNumArr = new int[MAX_PEER_NUM]; /* config file에서 읽어온 피어들의 port number */
    static int[] peerSeederList = new int[MAX_PEER_NUM]; /* 해당 프로토콜 내에 존재하는 피어들의 시더여부 1=시더, 0=다운로 */
    
    static int[] friendsArr = new int[MAX_FRIENDS_NUM]; /* 해당 피어의 친구들에 대한 인덱스를 저장하고 있는 배열 */
    static int friendsIndex = 0; /* friend배열의 index */
    static byte[][] friendsChunkMap = new byte[MAX_PEER_NUM + 1][]; /* 모든 피어들의 청크맵을 저장해두고, 해당 피어가 친구일경우 여기서꺼내옴 */
    static String[] friendsStatus = new String[MAX_PEER_NUM + 1]; /*이하 동일*/
    static int[] friendsChunkSize = new int[MAX_PEER_NUM + 1]; /*이하 동일*/
    static int[] friendsChunkNum = new int[MAX_PEER_NUM + 1]; /*이하 동일*/
    
    /* 파일 정보에 대한 멤버변수 
    * 만약 자신이 시더일 경우 => 파일을 읽어오면서 초기화된다.
    * 만약 자신이 시더가 아닌경우 => 다른 피어에게 정보를 요청하며 초기화된다. */
    static String thisFileName;
    static int thisChunkSize;
    static int thisChunkNum;
    static byte[] thisChunkMap;
    static byte[][] thisFileData;
    
    /* 모든 피어가 시더이면 true가 되어서 서버가 종료된다 */
    static boolean allPeerIsSeeder = false;
~~~
### 메서드
~~~java
    static boolean readConfig() throws IOException {~}
    static boolean readFile(String fileName) throws IOException {~}
~~~
- readConfig() : config파일을 읽어와 배열에 정보를 저장한다
- readFile() : 입력받은 파일 이름을 File경로에서 읽어와 배열에 정보를 저장한다

### 메인
~~~java
    public static void main(String[] args) {~}
~~~
- 역할 :  필요한 파일들을 읽고, 공유변수들을 메모리에 올린다. Server를 실행시키고, Download Thread를 실행시킨다. 해당 피어가 시더가 되면, 해당 경로에 파일을 쓴다.

## PeerServerThread.java

### 생성자
~~~java
    public PeerServerThread(int listenPort) {~}
~~~
- 역할 : 메인쓰레드 Torrent로부터 listenport를 받아온다.

### 쓰레드 메인
~~~java
    @Override
    public void run() {~}
~~~
- 역할 : 서버 역할을 수행하는 쓰레드이다. 해당 listen port로 요청이 들어오면, 해당 요청을 UploadNeighborThread에게 위임한 후에 자신은 다시 다른 요청을 대기한다.

## DownloadNeighborThread.java

### 변수
~~~java
    /* Connection Socket과 통신을 하기 위한 스트림과 소켓 */
    Socket connectionSocket;
    OutputStream outputStream;
    InputStream inputStream;
    DataInputStream input;
    DataOutputStream output;
    
    /* UploadNeighborThread가 해당 쓰레드에게 보내는 응답을 저장하는 변수이다 */
    String response;
    
    /* 현재 해당 쓰레드가 접근하려는 Peer의 Index (config.txt파일의 index를 따른다)
    * 나 자신 = 0, 1~4 = 차례대로 피어1~4 */
    int peerIndex;
    int firstStartIndex; 	/* 처음에 응답을 요청할 peer Index */
    boolean alreadyConnected; /* 이미 친구목록에 있어 다른 쓰레드와 연결된 경우 */
    int[] randomChunk; /* Uploader에게 요청하기 위한 랜덤한 청크 인덱스를 저장하는 배열 */
    int randomChunklength; /* 랜덤한 청크 인덱스의 개수 */
~~~
### 생성자
~~~java
    public DownloadNeighborThread(int startIndex) {~}
~~~
- 역할 : 해당 쓰레드가 몇번째 피어에게 연결을 요청할 것인가에 대한 정보를 초기화한다.

### 메서드
~~~java
    void sendUTF(String Response) throws IOException {~}
    void sendINT(int command) throws IOException {~}
    void sendBYTE(byte[] data) throws IOException {~}
    String receiveUTF() throws IOException {~}
    int receiveINT() throws IOException {~}
    void receiveBYTE(byte[] destination) throws IOException {~}
    void receiveInformation(int index) throws SocketTimeoutException, IOException {~}
    void sendChunkMap() throws IOException {~}
    void sendMissingChunkIndex() throws IOException {~}
    void receiveChunkData() throws IOException {~}
    public boolean chunkFull(byte[] chunkMap) {~}
    boolean existInFriendList(int index) {~}
    boolean allPeerIsSeeder() {~}
    void findMissingChunkByRandom(int index) {~}
    synchronized void setInformation(int chunkSize, int chunkNum) {~}
    synchronized int getFriendArrIndex() {~}
    synchronized void writeData(int receivedChunknumber) throws IOException {~}
~~~
- sendUTF() : 각종 스트림에서 데이터 입출력을 편하게 하기 위해서 미리 선언해둔 메서드
- sendINT() : INT를 UploadNeighborThread에게 전송하는 메서드
- sendBYTE() : Byte[]를 UploadNeighborThread에게 전송하는 메서드
- receiveUTF() : UploadNeighborThread로부터 UTF를 전송받는 메서드
- receiveINT() : UploadNeighborThread로부터 INT를 전송받는 메서드
- receiveBYTE() : UploadNeighborThread로부터 Byte[]를 전송받는 메서드
- receiveInformation() : UploaderNeighborThread로부터 파일에 대한 정보를 전달받는 메서드. 만약, 내가 파일 정보를 가지고 있지 않은 경우, 파일 정보를 초기화해준다.
- sendChunkMap() : UploaderNeighborThread에게 자신이 가진 chunkMap을 전송하는 메서드
- sendMissingChunkIndex() : UploaderNeighborThread에게 자신이 가지지 않은 청크중 랜덤한 청크 요청을 보내는 메서드
- receiveChunkData() : UploaderNeighborThread로부터 요청한 청크에 대한 실제 byte[]데이터를 전송받는 메서드
- chunkFull() : 파라미터로 전달받은 청크가 가득찼는지 알려준다.
- existInFriendList() : 파라미터로 전달받은 인덱스가 친구 리스트에 들어있는지 확인해준다
- allPeerIsSeeder() : 모든 피어들이 시더가 되었는지 확인하는 함수
- findMissingChunkByRandom() : 내가 가진 청크맵과 피어가 가진 청크맵중에서 없는 청크 번호를 찾아서, 그중 랜덤으로 인덱스를 뽑아낸다
- setInformation() : 전달받은 정보를 바탕으로 내피어의 파일 정보를 초기화한다
- getFriendArrIndex() : 현재 자신이 사용할 친구배열의 인덱스를 받아오고, 덮어쓴다
- writeData() : 현재 자신의 피어의 청크 리스트에 청크 데이터를 쓴다

### 쓰레드 메인
~~~java
    @Override
    public void run() {~}
~~~
- 역할 : UploadNeighborThread에게 파일 다운로드에 필요한 정보를 요청하고, 정보들을 초기화하고 입출력을 통해 최종적으로 파일을 다운로드 받을 수 있도록 도와준다
- 자신의 chunkMap이 가득찰 때까지 모든 피어가 seeder가 될때까지 다른 피어에게 접근해 정보를 주고받는다
- UploadNeighborThread와 연결되면, friend관계를 맺고 파일 정보를 계속해서 주고받다가 오랜시간 청크 다운로드가 이루어지지 않거나, 연결 요청에 실패한 경우 다음 피어를 찾아 친구 요청을 한다

## UploadNeighborThread.java

### 변수
~~~java
    /* Connection Socket과 통신을 하기 위한 스트림과 소켓 */
    Socket connectionSocket;
    OutputStream outputStream;	
    InputStream inputStream;
    DataOutputStream output;
    DataInputStream input;
    
    /* DownloadNeighborThread가 해당 쓰레드에게 보내는 요청을 저장하는 변수이다 */
    String request; 
    
    /* DownloadNeighborThread가 보내는 청크맵 배열을 저장 */
    byte[] receivedChunkMap;
    	
    /* DownloadNeighborThread가 요청하는 청크에 대한 index가 저장되는 배열 */
    int[] requestChunkIndexList;
~~~
### 생성자
~~~java
    UploadNeighborThread(Socket connectionSocket) throws IOException {~}
~~~
- 역할 : 해당 connectionSocket과의 입출력 처리를 위해 미리 데이터 스트림을 열어둔다.

### 메서드
~~~java
    void sendUTF(String Response) throws IOException {~}
    void sendINT(int command) throws IOException {~}
    void sendBYTE(byte[] data) throws IOException {~}
    String receiveUTF() throws IOException {~}
    int receiveINT() throws IOException {~}
    void receiveBYTE(byte[] destination) throws IOException {~}
    public boolean receivedChunkFull() {~}
~~~
- sendUTF() : 각종 스트림에서 데이터 입출력을 편하게 하기 위해서 미리 선언해둔 메서드
- sendINT() : INT를 DownloadNeighborThread에게 전송하는 메서드
- sendBYTE() : Byte를 DownloadNeighborThread에게 전송하는 메서드
- receiveUTF() : UTF를 DownloadNeighborThread으로부터 받는 메서드
- receiveINT() : INT를 DownloadNeighborThread으로부터 받는 메서드
- receiveBYTE() : BYTE를 DownloadNeighborThread으로부터 받는 메서드
- receivedChunkFull() : DownloadThread가 보낸 chunkmap이 가득찼는지 검사하는 메서드

### 쓰레드 메인
~~~java
    @Override
    public void run() {~}
~~~
- 역할 : DownloadNeighborThread의 요청에 대해서 데이터 입출력을 담당하는 쓰레드
- 해당 DownloadNeighborThread가 청크가 가득찼다고 요청을 하거나, 연결을 종료해야만 하는 Request를 요청할때까지 계속 친구관계를 유지한다.

## upload쓰레드와 download쓰레드

업로드 쓰레드와 다운로드쓰레드는 서로 요청에 대해 응답을 주고 받는다

<img width="1677" alt="티키타" src="https://user-images.githubusercontent.com/53773223/69931382-6b2a1e00-150a-11ea-950a-2f0a33e716d2.png">

<img width="1679" alt="티키타카" src="https://user-images.githubusercontent.com/53773223/69931386-6bc2b480-150a-11ea-90b6-d8cfc8068e1a.png">
