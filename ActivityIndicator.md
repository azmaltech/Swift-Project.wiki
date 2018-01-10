   var homeActivityIndicator = UIActivityIndicatorView()

        homeActivityIndicator = UIActivityIndicatorView(frame: CGRect(x: 0, y: 0, width: 50, height: 50))

        homeActivityIndicator.activityIndicatorViewStyle = UIActivityIndicatorViewStyle.gray
        homeActivityIndicator.backgroundColor = .red
        homeActivityIndicator.layer.cornerRadius = 10
        homeActivityIndicator.clipsToBounds = true
        homeActivityIndicator.center = self.view.center

        self.view.addSubview(homeActivityIndicator)