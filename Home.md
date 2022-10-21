
<br>
<br>

# 🏃🏻 기술적 도전

## ⚙️ Json 포맷 데이터 활용

```swift
// 변경 전,
private func jsonDecoding() {
    let jsonDecoder: JSONDecoder = JSONDecoder()
    guard let dataAsset: NSDataAsset = NSDataAsset(name: "exposition_universelle_1900") else { return }
        
       do {
        expositionParis = try jsonDecoder.decode(ExpositionParis.self, from: dataAsset.data)
       } catch {
        print(error.localizedDescription)
       }
   }

// 변경 후,
 extension JSONDecoder {
    static let jsonDecoder: JSONDecoder = JSONDecoder()
    
    static func decodeData<T: Decodable>(_ assetName: String, to dataType: T.Type) -> T? {
        guard let dataAsset: NSDataAsset = NSDataAsset(name: assetName) else {
            return nil
        }
        
        do {
            return try Self.jsonDecoder.decode(T.self, from: dataAsset.data)
        } catch {
            return nil
        }
    }
}

```


- JSON 포맷의 데이터를 디코딩을 통해 미리 만들어준 struct 인스턴스에 파싱해주었습니다.

- 초기에는 함수를 통해 뷰컨 내부에 디코딩하는 메서드를 구현해주었지만, 전역에서 활용하는데 제한이 있어 `JSONDecoder`의 기능을 `extension` 통해 `타입메서드`로 접근할 수 있도록 확장해주었습니다. 


<br>
<br>
<br>
<br>
<br>

## ⚙️ TableView의 활용 (+ TableViewCell)
```swift

extension EntryViewController: UITableViewDataSource {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        guard let items = items else { return 0 }
        return items.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: customCell, for: indexPath) as? EntryTableViewCell else { return UITableViewCell() }
        
        guard let items = items else { return UITableViewCell() }
        
        cell.entryImageView.image = UIImage(named: items[indexPath.row].imageName)
        cell.entryLabel.text = items[indexPath.row].name
        cell.entrySubLabel.text = items[indexPath.row].shortDesc
        
        return cell
    }
}

```

- JSON 포맷의 데이터를 파싱한 후, 인스턴스에 저장된 값을 `TableView, TableViewCell`을 활용하여 나타내 보았습니다.

- 구현할 셀의 오토레이아웃 적용 및 `cellForRowAt` 메서드를 통해 셀이 `Reuse`될 때, 내부 로직의 부담을 줄여주기위하여 별도로 `TableViewCell`을 만들고 그것을 통해 커스텀 셀을 구현해주었습니다.

- 셀 선택시, 화면전환은 navigtaionController-seuge를 통해서 처리해주었고, 별도의 섹션이나 헤더푸터가 존재하지않으며, 추가적인 액션이 없기에 `UITableViewDelegate` 프로토콜으은 채택하지않았습니다.


<br>
<br>
<br>
<br>
<br>
<br>
<br>

# 🚀 트러블 슈팅

## 📌 화면 전환시 데이터 전달
```swift
// ViewController
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
       guard let detailEntryViewController: DetailEntryViewController = segue.destination as? DetailEntryViewController else { return }
       guard let indexPath = tableView.indexPathForSelectedRow else { return }
        
       detailEntryViewController.jsonName = items?[indexPath.row].name
       detailEntryViewController.jsonDesc = items?[indexPath.row].desc
       detailEntryViewController.jsonImageName = items?[indexPath.row].imageName
   }
}
```
- 초기에는 스토리보드에서 segue를 통해서 데이터를 전달하는 방식을 채택하였습니다.`prepare` 메서드를 호출하고 전달할 뷰컨트롤러를 타입캐스팅하였고, 인스턴스에 접근하여 직접 값을 지정해주는 방법으로 데이터를 전달하였습니다.

- 하지만, 이 방식은 전달할 뷰컨트롤러의 프로퍼티에 직접 접근하고, 해당 컨트롤러에 직접적으로 의존하고 있는 형태이므로 VC간 결합도를 고려하지않은 코드라고 판단하였습니다. 따라서, VC간 서로 의존하지 않아 결합성 문제를 해결 할 수 있는 `Delegate`를 이용하여 데이터를 주고 받도록 리팩토링 하였습니다.
<br>
<br>
<br>
<br>
<br>

## ⚙️ ScrollView 오토레이아웃 

#### **contentLayoutGuide**

The layout guide based on the untranslated content rectangle of the scroll view.

→ 오토 레이아웃을 잡아줄 때 사용해야한다.

#### **frameLayoutGuide**

The layout guide based on the untransformed frame rectangle of the scroll view.

→ 프레임을 기반으로 한 레이아웃 가이드

- 만국박람회 프로젝트에서는 
- 
- View
    - Scroll View
        - View
                - StackView
의 계층으로 구현하였다.