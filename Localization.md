//
//  ViewController.swift
//  localization
//
//  Created by Vikki on 26/04/17.
//  Copyright © 2017 First. All rights reserved.
//


// First step : Add the languages.
// Second Step : add the string file.
// Third Step : configure string file for lacalization.
// Forth Step : add the keys to get the value.

// Now we ready to gets the value as language selection.

// Dear friends one point is missing. Take care name of string file is most important part of localization: Name must be as it is "Localizable"



import UIKit

class ViewController: UIViewController {
    
    

   
    
    var lblCountryName = UILabel()
    
    override func viewDidLoad()
    {
        super.viewDidLoad()
        
        self.view.backgroundColor = .lightGray
        
        lblCountryName.frame = CGRect(x: 10, y: 150, width: 200, height: 50)
      lblCountryName.backgroundColor = .white
        lblCountryName.text = "countryName"
        
        self.view.addSubview(lblCountryName)
        
        
        let englishBnt = UIButton()
        englishBnt.frame = CGRect(x: 10, y: 250, width: 80, height: 50)
        englishBnt.backgroundColor = .red
        englishBnt.setTitle("English", for: .normal)
        englishBnt.addTarget(self, action: #selector(englishBntClick), for: .touchUpInside)
        
        self.view.addSubview(englishBnt)
        
        
        let arbicBtn = UIButton()
        arbicBtn.frame = CGRect(x: 200, y: 250, width: 80, height: 50)
        arbicBtn.backgroundColor = .red
        arbicBtn.setTitle("Arabic", for: .normal)
        arbicBtn.addTarget(self, action: #selector(arbicBtnClick), for: .touchUpInside)
        
        self.view.addSubview(arbicBtn)
    }

 
    
     func englishBntClick(_ sender: UIButton)
    {
       self.lblCountryName.transform = CGAffineTransform(scaleX: 1.0, y: 1.0)
        let path = Bundle.main.path(forResource: "en", ofType: "lproj")
        let bundal = Bundle.init(path: path!)! as Bundle
        
        lblCountryName.text = bundal.localizedString(forKey: "counrtyName", value: nil, table: nil)
        
    }
    
    
    func arbicBtnClick(_ sender: UIButton) {
        
       self.lblCountryName.transform = CGAffineTransform(scaleX: -1.0, y: 1.0)
        
        let path = Bundle.main.path(forResource: "ar-SA", ofType: "lproj")
        let bundal = Bundle.init(path: path!)! as Bundle
        
        lblCountryName.text = bundal.localizedString(forKey: "counrtyName", value: nil, table: nil)
        
    }
  
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
     
  
    }


}

