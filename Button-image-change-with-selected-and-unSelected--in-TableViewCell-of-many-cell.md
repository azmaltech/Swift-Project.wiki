
    import UIKit


    class HomeViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
    
    @IBOutlet weak var homeTableView: UITableView!
    
    var arrayButton = [Int]()
    
    let mainArray = ["1","2","3","4","5","6","7","8","9","10","11","12","13","14","15","16"]
    
    
    override func viewDidLoad() {

        super.viewDidLoad()
        
        self.homeTableView.delegate = self
        self.homeTableView.dataSource = self
        
        for elements in mainArray {

            arrayButton.append(0)
        }
    }
    
    func numberOfSections(in tableView: UITableView) -> Int {
        
        return 1
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 10
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        let cell = tableView.dequeueReusableCell(withIdentifier: "HomeTableViewCell", for: indexPath) as! HomeTableViewCell
        
        cell.bookMarkBtn.addTarget(self, action: #selector(bookMarkBtnClick(sender:)), for: .touchUpInside)
        
        if(arrayButton[indexPath.row] == 1) {

            cell.bookMarkBtn.setImage(UIImage(named: "favorite_blue"), for: UIControlState.normal)
            print("bookmark btn click 0")
        }
        else {

            cell.bookMarkBtn.setImage(UIImage(named: "favorite_white"), for: UIControlState.normal)
            print("bookmark btn click 1")
        }
        cell.bookMarkBtn.tag = indexPath.row
        
        return cell
    }
    
    @objc func bookMarkBtnClick(sender: UIButton) {

        if(arrayButton[sender.tag] == 1){

            arrayButton[sender.tag] = 0
            print("bookmark btn click 00")
            sender.setImage(UIImage(named: "favorite_white"), for: UIControlState.normal)
        }
        else {

            arrayButton[sender.tag] = 1
            print("bookmark btn click 11")
            
            sender.setImage(UIImage(named: "favorite_blue"), for: UIControlState.normal)
        }
    }
    
    
    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {

        return self.view.frame.size.height
        
    }
}


     class HomeTableViewCell: UITableViewCell {
    
    @IBOutlet weak var bookMarkBtn: UIButton!
    
    
    
    override func awakeFromNib() {

        super.awakeFromNib()
        
    }
    
    
    
    
}






