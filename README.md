# Learning to manage AWS EKS with Terraform

This project is an application of [this tutorial](https://dev.to/mariehposa/managing-aws-eks-with-terraform-4ma8). **It describes a very basic way to set up a K8s cluster with a nginx deployment**

Prior to this I have completed the highly recommended course on [Udemy to understand the basics of Kubernetes](https://www.udemy.com/course/learn-kubernetes/?couponCode=MT40825)

## 🧠 Gotcha - key points to remember
### IAM Role for EKS Cluster to manage AWS services
````text
resource "aws_iam_role" "eks_role" {
  name = "eks-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = ["eks.amazonaws.com", "ec2.amazonaws.com"]
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "eks_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role_policy_attachment" "eks_node_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}

resource "aws_iam_role_policy_attachment" "eks_ec2_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}
````

### Terraform authenticates against EKS through an authentication token from AWS IAM
````text
provider "kubernetes" {
  host                   = aws_eks_cluster.eks_cluster.endpoint
  cluster_ca_certificate = base64decode(aws_eks_cluster.eks_cluster.certificate_authority.0.data)
  token                  = data.aws_eks_cluster_auth.eks_auth.token
}

data "aws_eks_cluster_auth" "eks_auth" {
  name = aws_eks_cluster.eks_cluster.name
}
````

### Estimated time for Provisioning EKS  
I have observed that provisioning and/or destroying cluster and nodes can take up to 20min. 

It happened Terraform times out while destroying as it takes too long. In this case, I manually deleted the cluster on AWS Console.