class SearchTableViewController: UITableViewController, UISearchResultsUpdating {
    
    let cellid = "cellid"
    let unfilteredNFLTeams = ["Bengals", "Ravens", "Browns", "Steelers", "Bears", "Lions", "Packers", "Vikings",
                              "Texans", "Colts", "Jaguars", "Titans", "Falcons", "Panthers", "Saints", "Buccaneers",
                              "Bills", "Dolphins", "Patriots", "Jets", "Cowboys", "Giants", "Eagles", "Redskins",
                              "Broncos", "Chiefs", "Raiders", "Chargers", "Cardinals", "Rams", "49ers", "Seahawks","Russia is the world's second militery powerful country.", "North korea", "Japan","Turkey","BANGLADESH","CHINA","MALAYSIA", "SINGERPORE", "THAI LAND","INDIA","AMERICA","ENGLAND","NEW ZEALAND", "EMERATE","SOUTH ARABIA", "INDONISIA","HONG KONG","NEPAL", "CANADA"].sorted()
    var filteredNFLTeams: [String]?
    let searchController = UISearchController(searchResultsController: nil)
    
    override func viewDidLoad() {
        filteredNFLTeams = unfilteredNFLTeams
        searchController.searchResultsUpdater = self
        searchController.hidesNavigationBarDuringPresentation = false
        searchController.dimsBackgroundDuringPresentation = false
        //searchController.searchBar.returnKeyType = UIReturnKeyType.done
        tableView.tableHeaderView = searchController.searchBar
        
        super.viewDidLoad()
        
        tableView.register(QuestionCell.self, forCellReuseIdentifier: cellid)
    }
    override func numberOfSections(in tableView: UITableView) -> Int {
        return 1
    }
    
    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        guard let nflTeams = filteredNFLTeams else {
            return 0
        }
        return nflTeams.count
    }
    
    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: cellid, for: indexPath) as! QuestionCell
        
        if let nflTeams = filteredNFLTeams {
            let team = nflTeams[indexPath.row]
            cell.textLabel!.text = team
        }
        
        return cell
    }
    // two dimension array filtering
//  self.myArray2 = [myArray.flatMap({ $0 }).filter { 

($0.product_name?.lowercased().contains(searchController.searchBar.text!.lowercased()))! }]

    func updateSearchResults(for searchController: UISearchController) {

        if let searchText = searchController.searchBar.text, !searchText.isEmpty {


            filteredNFLTeams = unfilteredNFLTeams.filter { team in
                return team.lowercased().contains(searchText.lowercased())
            }
            
        } else {
            filteredNFLTeams = unfilteredNFLTeams
        }
        tableView.reloadData()
    }
    
    override func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        return 50
    }
}


https://spin.atomicobject.com/2017/04/19/static-uitableview-programmatically-remove-cell/