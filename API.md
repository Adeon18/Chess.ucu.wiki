API

lichess API  має багато можливостей, легко отримати ключ, багато модливостей доступні навіть і без нього  
можна використовувати для випробування ефективності нашого боту, та звіряти точність нашої оцінки позиції з їхньою  
простий скрипт нижче повертає аналіз позиції, пропонує наступні ходи, та дає оцінку того, в якого з гравців перевага  
lichess це один з гігантів онлайн шахів, тож їх API можна довіряти і очікувати що воно не "зникне завтра"  

подавати данні про ситуацію на дошці необхідно в форматі FEN   
(опис за посиланням https://en.wikipedia.org/wiki/Forsyth–Edwards_Notation#:~:text=Forsyth-Edwards%20Notation%20(FEN),Scottish%20newspaper%20journalist%20David%20Forsyth.)  
коротко кажучи, спочатку через слеш передаються стани всіх рядків (вид зі сторони білих), білі фігури великими буквами, чорні - маленькими  
фігури позначаються абривіатурами від англійських їх назв (p - pawn, n - knight, r - rook, q - queen, k - king, b - bishop)  
пусті поля позначаються цифрою що означає їх кількість, зліва направо  
також передається інформація про можливість рокіровки, і про можливість бою піхотинців на проході  

приклад скрипту та відповіді:
```
import requests
from pprint import pprint

link = "https://lichess.org/api/cloud-eval"
result = requests.get(link, params ={"fen":"rnbqkbnr/ppp1pppp/8/3pP3/8/8/PPPP1PPP/RNBQKBNR b KQkq - 0 2"})

pprint(result.content)
```

```
(b'{"fen":"rnbqkbnr/ppp1pppp/8/3pP3/8/8/PPPP1PPP/RNBQKBNR b KQkq - 0 2","knodes'                                                                                                                                            
 b'":13409097,"depth":49,"pvs":[{"moves":"c8f5 d2d4 e7e6 c2c3 c7c5 f1b5 b8d7 g1'                                                                                                                                            
 b'e2 a7a6 b5d3","cp":-29}]}')
```