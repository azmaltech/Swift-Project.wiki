http://www.seemuapps.com/swift-search-bar-tutorial

import UIKit

class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UISearchResultsUpdating {

    @IBOutlet var tableView: UITableView!
    
    
    struct Cake {

        var name = String()
        var size = String()
    }
    
    var cakes = [Cake(name: "Red Velvet", size: "Small"),
                 Cake(name: "Brownie", size: "Medium"),
                 Cake(name: "Bannna Bread", size: "Large"),
                 Cake(name: "Vanilla", size: "Small"),
                 Cake(name: "Minty", size: "Medium"),
                 Cake(name: "BANGLADESH", size: "BD"),
                 Cake(name: "CHINA", size: "CN"),
                 Cake(name: "MALAYSIA", size: "MY"),
                 Cake(name: "SINGERPORE", size: "SG"),
                 Cake(name: "THAI LAND", size: "THAI"),
                 Cake(name: "INDIA", size: "ID"),
                 Cake(name: "AMERICA", size: "USA"),
                 Cake(name: "ENGLAND", size: "UK"),
                 Cake(name: "NEW ZEALAND", size: "NZ"),
                 Cake(name: "EMERATE", size: "UAE"),
                 Cake(name: "SOUTH ARABIA", size: "SA"),
                 Cake(name: "INDONISIA", size: "INDO"),
                 Cake(name: "HONG KONG", size: "HK"),
                 Cake(name: "NEPAL", size: "NP"),
                 Cake(name: "CANADA", size: "CAN")]
    
    var filteredCakes = [Cake]()
    
    let searchController = UISearchController(searchResultsController: nil)
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        filteredCakes = cakes
        
        searchController.searchResultsUpdater = self
        searchController.dimsBackgroundDuringPresentation = false
        definesPresentationContext = true
        //searchController.searchBar.returnKeyType = UIReturnKeyType.done
        tableView.tableHeaderView = searchController.searchBar
        
        self.tableView.register(UITableViewCell.self, forCellReuseIdentifier: "cell")
    }
    
    func updateSearchResults(for searchController: UISearchController) {
        // If we haven't typed anything into the search bar then do not filter the results
        if searchController.searchBar.text! == "" {
            filteredCakes = cakes
        } else {

// two dimension array filtering
//  self.myArray2 = [myArray.flatMap({ $0 }).filter { 

($0.product_name?.lowercased().contains(searchController.searchBar.text!.lowercased()))!
 }]
        // Filter the results
            filteredCakes = cakes.filter { $0.name.lowercased().contains(searchController.searchBar.text!.lowercased()) }
        }
        
        self.tableView.reloadData()
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return self.filteredCakes.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 	{
        let cell: UITableViewCell = UITableViewCell(style: UITableViewCellStyle.subtitle, reuseIdentifier: "cell")
        
        cell.textLabel?.text = self.filteredCakes[indexPath.row].name
        cell.detailTextLabel?.text = self.filteredCakes[indexPath.row].size
        
        return cell
    }
    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        return 80
    }
    
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        print("Row \(indexPath.row) selected")
    }

}

