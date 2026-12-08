## 기존에 깔린 matplotlib, pandas 등이랑 충돌하지 않게 clone한 폴더 내부에 가상환경을 만들고 거기에서 requirements.txt를 설치하세요  
  
  
### 방법 A: 커널로 등록하기 (추천)

python -m venv aice-env  
source aice-env/Scripts/activate  
pip install -r requirements.txt  
pip install ipykernel  
python -m ipykernel install --user --name aice-env --display-name "AICE (venv)"  

등록은 한 번만 하면 되고, 그 뒤엔 터미널을 꺼도 돼요.  
JupyterLab 오른쪽 위 커널 이름을 눌러서 **"AICE (venv)"**를 고르면 돼요. 목록에 안 보이면 브라우저를 새로고침해요.  
확인은 노트북에서 import sys; sys.executable를 실행해서 경로가 ...\aice-env\Scripts\python.exe로 나오면 돼요.  

### 방법 B: 가상환경 안에서 JupyterLab 실행하기  
activate한 터미널에서 pip install jupyterlab 후 jupyter lab으로 켜면, 그 JupyterLab은 처음부터 가상환경 Python을 써요. 다만 이 경우엔 그 터미널을 켜둬야 해요.

